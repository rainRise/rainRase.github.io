---
title: spring-ai.ts
published: 2026-08-20
description: 'api.ts'
image: '/assets/desktop-banner/17.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# Spring AI 学习笔记（进阶篇）

---

## 目录

1. [结构化输出 entity()](#1-结构化输出-entity)
2. [Agent 模式：多 ChatClient 分工协作](#2-agent-模式多-chatclient-分工协作)
3. [Sinks 流式推送与手动编排](#3-sinks-流式推送与手动编排)
4. [Function Calling / Tools 基础](#4-function-calling--tools-基础)
5. [Tools 编程式注册 MethodToolCallback](#5-tools-编程式注册-methodtoolcallback)
6. [Tools + Spring Security 权限控制](#6-tools--spring-security-权限控制)
7. [RAG 检索增强生成](#7-rag-检索增强生成)
8. [MCP 模型上下文协议](#8-mcp-模型上下文协议)
9. [Ollama 本地部署实战](#9-ollama-本地部署实战)
10. [JPA + H2 + 事务](#10-jpa--h2--事务)
11. [ChatClient 完整组装实战](#11-chatclient-完整组装实战)
12. [Tools 设计最佳实践](#12-tools-设计最佳实践)

---

## 1. 结构化输出 entity()

### 知识点：把模型回答直接转成 Java 对象

`ChatClient.call().entity(Class)` 会让模型返回 **JSON**，再用 Jackson 反序列化为指定类型。这是 Agent 系统的基石——模型输出"可解析的数据"，而不是自由文本。

```java
// 伪代码：结构化输出
record Job(JobType jobType, Map<String, String> keyInfo) {
    enum JobType { CANCEL, QUERY, OTHER }
}

// 让模型理解"退票"任务 → 输出 {jobType:"CANCEL", keyInfo:{name:"张三", orderNo:"123"}}
AiJob.Job job = planningChatClient.prompt()
    .user("我要退票，订单号123")
    .call()
    .entity(AiJob.Job.class);   // ← 核心：指定目标类型

// 拿到的是对象，直接 switch 分发处理
switch (job.jobType()) {
    case CANCEL -> handleCancel(job.keyInfo());
    case QUERY  -> handleQuery(job.keyInfo());
    case OTHER  -> fallbackToBot();
}
```

### 知识点：配合 System Prompt 约束输出格式

**只靠 entity() 不够**，必须在系统提示词里明确告诉模型"如何填字段"，否则模型会输出不符合要求的 JSON。

```java
// 伪代码：系统提示词约束任务识别规则
ChatClient planningChatClient = ChatClient.builder(chatModel)
    .defaultSystem("""
        # 票务助手任务拆分规则
        ## 1.要求
        ### 1.1 根据用户内容识别任务

        ## 2.任务
        ### 2.1 JobType:退票(CANCEL) 要求用户提供姓名和预定号，或者从对话中提取
        ### 2.2 JobType:查票(QUERY) 要求用户提供预定号，或者从对话中提取
        ### 2.3 JobType:其他(OTHER)
        """)
    .build();
// 提示词写得好 = 输出的结构化数据才可靠
```

### 核心流程

```
用户消息 → System Prompt(规则) + User Message → 模型 → JSON
                                                      ↓
              switch(jobType)  ← Jackson反序列化 ← entity(Job.class)
```

---

## 2. Agent 模式：多 ChatClient 分工协作

### 知识点：一个 Agent = 一个专职 ChatClient

与其让一个模型"又规划又执行"，不如注册**多个专职 ChatClient Bean**，每个有独立的系统提示词、参数、记忆，各司其职。

```java
// 伪代码：注册两个专职 ChatClient（注意方法名 = Bean 名）
@Configuration
public class AiConfig {

    /** 规划 Agent：负责识别任务类型（温度低 = 更稳定精确） */
    @Bean
    public ChatClient planningChatClient(OpenAiChatModel model, ChatMemory memory) {
        return ChatClient.builder(model)
                .defaultSystem("你是任务规划器，负责把用户请求分类为 CANCEL/QUERY/OTHER...")
                .defaultAdvisors(MessageChatMemoryAdvisor.builder(memory).build())
                .defaultOptions(OpenAiChatOptions.builder().temperature(0.4).build())  // 低温=精准
                .build();
    }

    /** 执行 Agent：负责聊天对话（温度高 = 更友好活泼） */
    @Bean
    public ChatClient botChatClient(OpenAiChatModel model, ChatMemory memory) {
        return ChatClient.builder(model)
                .defaultSystem("你是一个YPY航空智能助手，用友好语气帮助用户...")
                .defaultAdvisors(MessageChatMemoryAdvisor.builder(memory).build())
                .defaultOptions(OpenAiChatOptions.builder().temperature(1.2).build())  // 高温=有创意
                .build();
    }
}

// ===== 使用：按需 @Autowired 指定 Bean =====
@RestController
public class MultiModelController {
    @Autowired ChatClient planningChatClient;   // 规划
    @Autowired ChatClient botChatClient;         // 对话
}
```

### 关键点

| 设计 | 说明 |
|------|------|
| 多个 `@Bean ChatClient` | Bean 方法名即 Bean 名，按名注入 |
| 不同的 temperature | 规划任务用低温（0.4，精准），聊天用高温（1.2，活泼） |
| 共享 ChatMemory | 两个 Agent 共享同一对话记忆，上下文连续 |
| 注意点 | 同类型多 Bean 时**不能**用 `@Autowired` 无参注入，必须 `@Qualifier` 或按名注入 |

---

## 3. Sinks 流式推送与手动编排

### 知识点：`Sinks.Many<String>` 手动控制流式输出

正常 `Flux` 是由事件源驱动的；而 `Sinks` 允许你**手动**往流里推数据，实现"先输出状态，再输出结果"的混合流。

```java
// 伪代码：Sinks 手动编排流
@GetMapping(value = "/stream", produces = "text/stream;charset=utf-8")
Flux<String> stream(@RequestParam String message) {

    // 1. 创建手动发射器：单播 + 背压缓冲
    Sinks.Many<String> sink = Sinks.many().unicast().onBackpressureBuffer();

    // 2. 先推一条状态信息
    sink.tryEmitNext("正在计划任务...<br/>");

    // 3. 异步执行（不阻塞请求线程）
    new Thread(() -> {
        AiJob.Job job = planningChatClient.prompt().user(message).call()
                .entity(AiJob.Job.class);

        switch (job.jobType()) {
            case CANCEL -> {
                sink.tryEmitNext("退票成功！<br/>");
                sink.tryEmitComplete();              // 结束流
            }
            case QUERY -> {
                sink.tryEmitNext("正在查询订单:xxxx <br/>");
                sink.tryEmitComplete();
            }
            case OTHER -> {
                // 把 botChatClient 的流式内容"转发"到 sink
                botChatClient.prompt().user(message).stream().content()
                        .doOnNext(sink::tryEmitNext)          // 每个token推入sink
                        .doOnComplete(() -> sink.tryEmitComplete())  // 完成后结束
                        .subscribe();
            }
        }
    }).start();

    // 4. 返回给浏览器
    return sink.asFlux();
}
```

### 核心 API

| API | 作用 |
|-----|------|
| `Sinks.many().unicast().onBackpressureBuffer()` | 单播（1个订阅者）+ 背压缓冲 |
| `sink.tryEmitNext(x)` | 手动推一条数据 |
| `sink.tryEmitComplete()` | 手动结束流 |
| `sink.asFlux()` | 转成 Flux 返回给前端 |
| `produces = "text/stream"` | 让浏览器收到 SSE 流 |

### 为什么用 Sinks

```
用户请求
  ├── planningAgent 判断任务（约1-3秒，无输出）
  ├── 手动推送 "正在计划任务..."   ← 用户体验好，知道系统在工作
  ├── 根据任务类型分发
  │     ├── 简单任务 → 直接 push 结果 + Complete
  │     └── 聊天任务 → 转发模型 Flux 到 sink
  └── 结束
```

---

## 4. Function Calling / Tools 基础

### 知识点：让模型调用你的 Java 方法

大模型训练数据有时间截止，且无法访问你的数据库/业务系统。**Tools** 机制让模型在需要时主动调用你注册的方法，并把结果纳入回答。

```java
// 伪代码：注解式注册 Tool
@Service
public class ToolService {

    /** @Tool 声明这是一个可被模型调用的工具 */
    @Tool(description = "退票")
    public String cancel(
            @ToolParam(description = "预定号，可以是纯数字") String ticketId,
            @ToolParam(description = "退票人，必须为人的真实姓名") String name
    ) {
        ticketService.cancel(ticketId, name);
        return "退票成功";
    }
}

// ===== 注册给 ChatClient =====
ChatClient chatClient = builder
        .defaultTools(toolService)   // ← 传入 Bean，扫描其 @Tool 方法
        .build();

// ===== 用户说"我要退票 1001，张三" =====
// 模型自动识别需要调用 cancel(ticketId="1001", name="张三")
String reply = chatClient.prompt().user("我要退票").call().content();
// 内部流程：模型 → 输出 tool_call → Spring AI 执行 cancel() → 结果回传模型 → 生成最终回复
```

### @Tool / @ToolParam 注解

| 注解 | 位置 | 作用 |
|------|------|------|
| `@Tool(description)` | 方法 | 声明工具，description 描述给模型看 |
| `@ToolParam(description)` | 参数 | 描述每个参数含义，帮助模型正确填值 |
| `@ToolParam(required)` | 参数 | 标记是否必填 |

**关键理解**：description 是写给模型看的"使用说明书"，写得越清楚，模型调用越准确。

### 底层原理

```
用户: "我要退票"
        ↓
模型分析 → 判断需要 cancel() 工具
        ↓
输出结构化 tool_call: {name:"cancel", arguments:{ticketId:"...", name:"..."}}
        ↓
Spring AI 拦截 → 反射调用你的 Java 方法
        ↓
返回结果给模型 → 模型生成最终自然语言回复
```

---

## 5. Tools 编程式注册 MethodToolCallback

### 知识点：完全手写工具定义（不需要 @Tool 注解）

当工具定义需要**动态生成**（如按用户角色从数据库加载）时，用 `ToolDefinition` + `MethodToolCallback` 编程式构建。

```java
// 伪代码：编程式构建 Tool
public List<ToolCallback> getToolCallList(ToolService toolService) {

    // 1. 反射找到要暴露的方法
    Method method = ReflectionUtils.findMethod(
            ToolService.class, "cancel", String.class, String.class);

    // 2. 手动编写工具定义（等价于 @Tool 注解信息）
    ToolDefinition toolDefinition = ToolDefinition.builder()
            .name("cancel")
            .description("退票")
            .inputSchema("""   // ← JSON Schema 描述参数结构
                {
                    "type": "object",
                    "properties": {
                        "ticketId": { "type": "string", "description": "预定号，可以是纯数字" },
                        "name": { "type": "string", "description": "退票人，必须为人的真实姓名" }
                    },
                    "required": ["ticketId", "name"]
                }
                """)
            .build();

    // 3. 组装 ToolCallback
    ToolCallback toolCallback = MethodToolCallback.builder()
            .toolDefinition(toolDefinition)
            .toolMethod(method)        // 要调用的方法
            .toolObject(toolService)   // 方法所属对象
            .build();

    return List.of(toolCallback);
}
```

### 对比两种方式

| 方式 | 适用场景 | 优点 |
|------|----------|------|
| `@Tool` 注解 | 静态工具 | 代码简洁，声明式 |
| `MethodToolCallback` | 动态工具（按角色/权限加载） | 灵活，可编程生成 |

**应用场景**：把工具定义和权限资源一起存储在数据库中，根据用户角色动态决定暴露哪些工具。

---

## 6. Tools + Spring Security 权限控制

### 知识点：用 @PreAuthorize 给工具加权限

AI 调用工具时同样走 Spring Security，可以在工具方法上做鉴权，防止"模型被诱导执行越权操作"。

```java
// 伪代码：工具方法加权限控制
@Tool(description = "退票")
@PreAuthorize("hasRole('ADMIN')")   // ← 只有ADMIN角色才能触发
public String cancel(
        @ToolParam(description = "预定号") String ticketId,
        @ToolParam(description = "退票人") String name
) {
    // 从 SecurityContext 拿到当前登录用户（不是模型编造的name！）
    String username = SecurityContextHolder.getContext().getAuthentication().getName();
    ticketService.cancel(ticketId, username);
    return username + "退票成功";
}
```

### 配套安全配置

```java
// 伪代码：内存用户 + 方法级安全
@Configuration
@EnableMethodSecurity   // ← 开启 @PreAuthorize 支持
public class SecurityConfig {

    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails user  = User.withUsername("user1").password("pass1").roles("USER").build();
        UserDetails admin = User.withUsername("admin").password("pass2").roles("ADMIN").build();
        return new InMemoryUserDetailsManager(user, admin);
    }

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                .authorizeHttpRequests(authz -> authz
                        .requestMatchers("/tool").permitAll()   // 对话接口放行
                        .anyRequest().authenticated())
                .formLogin(Customizer.withDefaults());          // 表单登录
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return NoOpPasswordEncoder.getInstance();  // 演示用明文密码（生产用BCrypt）
    }
}
```

### 安全最佳实践

```
1. 不要信任模型的参数 → 用 SecurityContextHolder 取真实用户名
2. 敏感操作（删除/退款）→ 必须加 @PreAuthorize 或内部校验
3. 高权限操作 → 引导用户显式确认后再调用（见 flight-booking 的"确认"机制）
```

---

## 7. RAG 检索增强生成

### 知识点：把企业知识文档"喂"给模型

RAG（Retrieval-Augmented Generation）流程：文档 → 切分 → 向量化 → 存入向量库 → 提问时检索相关片段 → 拼进提示词。

### 完整 RAG 管道

```java
// 伪代码：RAG 三步走
@Configuration
public class AiInfrastructureConfig {

    /** 步骤3：内存向量库（Ollama 的 embedding 模型负责向量化） */
    @Bean
    public VectorStore vectorStore(EmbeddingModel embeddingModel) {
        return SimpleVectorStore.builder(embeddingModel).build();
    }

    /** 启动时：把服务条款文档加载进向量库 + 初始化演示数据 */
    @Bean
    CommandLineRunner initData(
            VectorStore vectorStore,
            FlightBookingService service,
            @Value("classpath:rag/terms-of-service.txt") Resource termsDoc) {
        return args -> {
            // 步骤1：TextReader 读取文档
            // 步骤2：TokenTextSplitter 按 token 切分成小块
            // 步骤3：写入向量库（内部自动调用 embedding 模型向量化）
            vectorStore.write(
                    new TokenTextSplitter().split(
                            new TextReader(termsDoc).read()));
            service.initDemoData();
        };
    }
}
```

### RAG 检索配置

```java
// 伪代码：在 ChatClient 挂载检索 Advisor
ChatClient chatClient = ChatClient.builder(model)
        .defaultAdvisors(
                QuestionAnswerAdvisor.builder(vectorStore)
                        .searchRequest(SearchRequest.builder()
                                .similarityThreshold(0.8d)  // 相似度阈值（低于此不采用）
                                .topK(6)                    // 返回最相似的前6条片段
                                .build())
                        .build()
        )
        .build();
```

### RAG 工作流程

```
启动时: 文档 → TextReader → TokenTextSplitter → SimpleVectorStore(向量库)
                                                     ↑ embedding模型向量化
提问时: "退票规则是什么？"
         ↓
QuestionAnswerAdvisor 拦截 → 把问题向量化 → 检索相似片段(前6条,相似度>0.8)
         ↓
把片段注入到用户消息 → 模型基于文档回答
```

### 关键组件

| 组件 | 作用 |
|------|------|
| `TextReader` | 读取纯文本/文档资源 |
| `TokenTextSplitter` | 按 token 数切分文档为小块（保证向量语义完整） |
| `SimpleVectorStore` | 内存向量库（生产用 PGVector/Redis/Milvus） |
| `EmbeddingModel` | 文本 → 向量（这里用 Ollama 的 nomic-embed-text） |
| `QuestionAnswerAdvisor` | 自动检索 + 注入上下文的 Advisor |

---

## 8. MCP 模型上下文协议

### 8.1 什么是 MCP

**MCP（Model Context Protocol）** 是 Anthropic 提出的开放协议，统一了"AI 应用 ↔ 工具/数据源"的连接方式。核心思想：**工具提供方做成独立进程（MCP Server），消费方（MCP Client）通过统一协议调用**。

```
传统方式: AI应用直接调用 SDK/API（每个工具一套集成方式）
MCP方式:  AI应用 ──MCP协议──► MCP Server（独立部署，提供工具/数据/资源）
             └─ 只需实现一次客户端，可接入任意 MCP Server
```

### 8.2 两种传输模式

| 模式 | 传输方式 | 适用场景 |
|------|----------|----------|
| **SSE** | HTTP + Server-Sent Events | 远程部署，服务器独立运行 |
| **Stdio** | 标准输入输出（子进程管道） | 本地部署，客户端自动启动 jar |

### 8.3 搭建 MCP Server（SSE 模式）

```java
// 伪代码：MCP 服务器 = 普通 Spring Boot 应用 + @Tool 服务
@SpringBootApplication
public class McpServerApplication {

    /** 把 @Tool 方法暴露为 MCP 工具 */
    @Bean
    public ToolCallbackProvider weatherTools(OpenMeteoService service) {
        return MethodToolCallbackProvider.builder()
                .toolObjects(service)   // 传入含 @Tool 方法的 Bean
                .build();
    }
}
```

```properties
# mcp-server 配置（SSE 模式，需 web 依赖 spring-ai-starter-mcp-server-webflux）
server.port=8088
spring.ai.mcp.server.name=my-weather-server
spring.ai.mcp.server.version=0.0.1
```

### 8.4 搭建 MCP Server（Stdio 模式）

```properties
# mcp-stdio-server 配置（无需 web 服务）
spring.main.web-application-type=none    # 关键：非 Web 应用
spring.ai.mcp.server.name=my-weather-server
spring.ai.mcp.server.version=0.0.1
```

```xml
<!-- 依赖区别：stdio 用 spring-ai-starter-mcp-server（无需 webflux） -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server</artifactId>
</dependency>
```

### 8.5 MCP 客户端连接

#### 方式一：代码方式（测试用）

```java
// 伪代码：SSE 客户端
var transport = new WebFluxSseClientTransport(
        WebClient.builder().baseUrl("http://localhost:8088").build());
new SampleClient(transport).run();

// 伪代码：Stdio 客户端（自动启动 jar 子进程）
var stdioParams = ServerParameters.builder("java")
        .args("-jar", "../mcp-stdio-server/target/mcp-stdio-server-1.0-SNAPSHOT.jar")
        .build();
var transport = new StdioClientTransport(stdioParams);
new SampleClient(transport).run();
```

```java
// 伪代码：通用客户端流程
public void run(McpClientTransport transport) {
    var client = McpClient.sync(transport).build();
    client.initialize();                       // 握手初始化
    client.ping();                             // 心跳
    ListToolsResult tools = client.listTools(); // 列出可用工具
    var result = client.callTool(new CallToolRequest(
            "getWeatherForecastByLocation",
            Map.of("latitude", "39.9042", "longitude", "116.4074")));  // 调用工具
    client.closeGracefully();
}
```

#### 方式二：配置文件方式（生产用）

```json
// mcp-servers-config.json
{
  "mcpServers": {
    "mcp-server-weather": {
      "command": "java",
      "args": ["-jar", "../mcp-stdio-server/target/mcp-stdio-server-1.0-SNAPSHOT.jar"],
      "env": {}
    }
  }
}
```

```properties
# application.yml 中声明 MCP 客户端配置
spring.ai.mcp.client.stdio.servers-configuration=classpath:/mcp-servers-config.json
```

### 8.6 把 MCP 工具注入 ChatClient

```java
// 伪代码：MCP 工具 + 本地工具一起注册
ChatClient chatClient = ChatClient.builder(model)
        .defaultTools(bookingTools)     // 本地 @Tool
        .defaultToolCallbacks(mcpTools) // MCP 服务器提供的工具（ToolCallbackProvider）
        .build();
```

### 运行顺序

```
1. 先打包 mcp-stdio-server: mvn -pl mcp-stdio-server -am package -DskipTests
2. 启动 flight-booking 主服务（自动读取 mcp-servers-config.json 连接 MCP）
3. 或手动启动 mcp-server（SSE模式:8088）再用 ClientSse 测试
```

---

## 9. Ollama 本地部署实战

### 知识点：完全本地免费运行 LLM + Embedding

```properties
# 配置 Ollama（本地模型服务）
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen3:4b          # 聊天模型（轻量级）
spring.ai.ollama.chat.options.temperature=1.0
spring.ai.ollama.embedding.options.model=nomic-embed-text:latest  # 向量模型
```

### 多模态（图片识别）

```java
// 伪代码：Ollama 视觉模型识别图片
var imageResource = new ClassPathResource("image.jpg");
var options = OllamaChatOptions.builder().model("gemma3").build();

ChatResponse response = ollamaChatModel.call(
        new Prompt(
                UserMessage.builder()
                        .text("识别图片内容")
                        .media(new Media(MimeTypeUtils.IMAGE_JPEG, imageResource))
                        .build(),
                options));
```

**依赖提醒**：需要 `spring-ai-starter-model-ollama` 依赖。

---

## 10. JPA + H2 + 事务

### 知识点：业务数据持久化

```java
// 伪代码：实体 + 仓库
@Entity
@Table(name = "booking")
public class Booking {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String bookingNumber;
    private LocalDate date;
    @ManyToOne @JoinColumn(name = "customer_id")
    private Customer customer;
    @Enumerated(EnumType.STRING)
    private BookingStatus bookingStatus;   // CONFIRMED/COMPLETED/CANCELLED
}

public interface BookingRepository extends JpaRepository<Booking, Long> {
    Optional<Booking> findByBookingNumber(String bookingNumber);  // 方法名派生查询
}
```

### @Transactional 事务

```java
// 伪代码：事务保证原子性
@Transactional   // 方法内所有DB操作要么全成功要么全回滚
public void cancelBooking(String bookingNumber, String name) {
    Booking booking = findBooking(bookingNumber, name);
    if (booking.getDate().isBefore(LocalDate.now().plusDays(2))) {
        throw new IllegalArgumentException("至少提前48小时才能取消");
    }
    booking.setBookingStatus(BookingStatus.CANCELLED);  // 实体状态改变
    // 无需显式 save —— 事务提交时 JPA 脏检查自动更新
}
```

### DTO 与实体分离

```java
// 伪代码：record DTO + @JsonInclude 控制序列化
@JsonInclude(JsonInclude.Include.NON_NULL)  // null 字段不输出
public record BookingDetails(String bookingNumber, String name, LocalDate date,
                             BookingStatus bookingStatus, String from, String to, String bookingClass) {
    // 静态工厂方法：实体 → DTO
    public static BookingDetails from(Booking booking) { ... }
}
```

**知识点**：
- `record` 是不可变数据传输对象，天然适合作为 API 返回和模型输出载体
- `@JsonInclude(NON_NULL)` 避免空字段泄漏给 AI/前端
- `@Transactional` 内抛异常自动回滚，让 Tool 层的 try-catch 捕获后返回错误信息

---

## 11. ChatClient 完整组装实战

### 知识点：生产级 ChatClient 的五件套

```java
// 伪代码：flight-booking 的完整组装
@Bean
public ChatClient chatClient(OllamaChatModel model,
                             ChatMemory chatMemory,
                             BookingTools bookingTools,       // 本地工具
                             ToolCallbackProvider mcpTools,   // MCP 工具
                             VectorStore vectorStore) {       // RAG 向量库
    return ChatClient.builder(model)
            // 1. 系统提示词：角色 + 规则 + 安全约束
            .defaultSystem("""
                ## 角色
                您是"图灵"航空公司的客户聊天支持代理，请以友好、乐于助人的方式回复。
                ## 要求
                1. 提供预订/取消信息前，必须获取：预订号、客户姓名
                2. 涉及增删改(除查询)的 function-call 前，必须等用户回复"确认"
                3. 请讲中文
                今天的日期是 {current_date}.
                """)
            // 2. 顾问链：记忆 + RAG检索 + 日志
            .defaultAdvisors(
                    PromptChatMemoryAdvisor.builder(chatMemory).build(),  // 对话记忆
                    QuestionAnswerAdvisor.builder(vectorStore)
                            .searchRequest(SearchRequest.builder()
                                    .similarityThreshold(0.8d).topK(6).build())
                            .build(),                                    // RAG
                    new SimpleLoggerAdvisor())                            // 日志
            // 3. 本地工具（@Tool 注解扫描）
            .defaultTools(bookingTools)
            // 4. MCP 工具
            .defaultToolCallbacks(mcpTools)
            .build();
}
```

### 系统提示词中的安全设计（重要）

```
1. 信息前置校验: 提供业务信息前必须拿到 预订号 + 姓名
   → 防止模型乱查，也是 Tools 的天然参数校验
2. 敏感操作二次确认: 增删改前必须等用户说"确认"
   → 防止模型被 prompt 注入诱导执行危险操作
3. 日期注入: {current_date} 占位符动态填充当天日期
   → 让模型知道"今天"，判断时间条件
```

### 三种 Advisor 对比（进阶篇补充）

| Advisor | 作用 | 与基础篇区别 |
|---------|------|--------------|
| `MessageChatMemoryAdvisor` | 注入历史消息列表 | 消息直接进上下文 |
| `PromptChatMemoryAdvisor` | 用 Prompt 模板包装记忆 | 可自定义记忆格式/顺序 |
| `QuestionAnswerAdvisor` | RAG 检索增强 | 自动检索向量库注入上下文 |

---

## 12. Tools 设计最佳实践

### 12.1 查询失败不打断对话

```java
// 伪代码：Tool 内部兜底，返回空 DTO 让 AI 继续引导
@Tool(description = "根据预定号和客户姓名查询机票预定详细信息")
public BookingDetails getBookingDetails(
        @ToolParam(description = "预定号") String bookingNumber,
        @ToolParam(description = "客户姓名") String name) {
    try {
        return flightBookingService.getBookingDetails(bookingNumber, name);
    } catch (Exception e) {
        logger.warn("查询失败: {}", NestedExceptionUtils.getMostSpecificCause(e).getMessage());
        // 关键：不抛异常，返回空 DTO
        // AI 看到空数据会主动追问用户信息，而不是报错中断
        return new BookingDetails(bookingNumber, name, null, null, null, null, null);
    }
}
```

### 12.2 写操作必须抛异常

```java
// 伪代码：改签/取消等写操作失败时抛异常 → 模型能感知失败
@Tool(description = "取消机票预定")
public String cancelBooking(...) {
    try {
        flightBookingService.cancelBooking(bookingNumber, name);
        return "取消成功，预定号 " + bookingNumber + " 已取消";
    } catch (Exception e) {
        throw e;  // 写操作失败必须让模型知道，否则用户以为成功了
    }
}
```

### 12.3 权限与安全总结

```
✅ 用 SecurityContextHolder 取真实用户（不信任模型编造的信息）
✅ 敏感操作加 @PreAuthorize 或二次确认机制
✅ Tool 方法尽量原子化、无状态
✅ description 写清楚参数约束（"必须为人的真实姓名"）
⚠️ 生产环境禁用 NoOpPasswordEncoder，改用 BCrypt
```

---

## 新增模块速查表

| 模块 | 版本栈 | 核心技术点 |
|------|--------|------------|
| `04more-model-structured-agent` | Spring AI 2.0.0 + Spring Boot 4.1.0 | entity() 结构化输出、多 ChatClient Agent、Sinks 流、Redis 记忆 |
| `05tools` | Spring AI 2.0.0 + Spring Boot 4.1.0 | @Tool/@ToolParam、MethodToolCallback、Spring Security 鉴权 |
| `06flight-booking/flight-booking` | Spring AI 1.0.0 + Spring Boot 3.2.5 | Ollama、RAG、MCP 客户端、JPA+H2、ChatClient 完整组装 |
| `06flight-booking/mcp-server` | Spring AI 1.0.0 + Spring Boot 3.2.5 | MCP Server（SSE 模式）、OpenMeteo 天气工具 |
| `06flight-booking/mcp-stdio-server` | Spring AI 1.0.0 + Spring Boot 3.2.5 | MCP Server（Stdio 模式） |

**注意**：`06flight-booking` 使用独立父子 POM（Spring AI 1.0.0 / Boot 3.2.5），与根工程（2.0.0 / 4.1.0）版本不同，是一个独立的多模块工程。

---

## 学习路径建议（进阶）

| 阶段 | 模块 | 掌握技能 |
|------|------|----------|
| 进阶1 | 04more | 结构化输出 entity()、Agent 分工、Sinks 流编排 |
| 进阶2 | 05tools | Function Calling 两种注册方式、工具权限控制 |
| 进阶3 | 06flight-booking | MCP 完整实战、RAG 管道、生产级 ChatClient 组装 |
| 实战 | 06flight-booking/frontend | Angular 前端对接 SSE 流式对话 |

---


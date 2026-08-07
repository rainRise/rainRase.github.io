---
title: aidiary-api.ts
published: 2026-06-03
description: 'api.ts'
image: '/assets/desktop-banner/17.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---


# Spring AI 学习笔记

> 基于 Spring AI 2.0.0（Spring Boot 4.1.0）的完整学习日志，涵盖从入门到进阶的核心知识点。

---

## 目录

1. [项目架构与依赖管理](#1-项目架构与依赖管理)
2. [ChatModel 基础用法](#2-chatmodel-基础用法)
3. [ChatClient 高级 API](#3-chatclient-高级-api)
4. [Prompt 提示词工程](#4-prompt-提示词工程)
5. [Advisor 顾问链](#5-advisor-顾问链)
6. [Chat Memory 对话记忆](#6-chat-memory-对话记忆)
7. [多模型平台路由](#7-多模型平台路由)
8. [流式输出](#8-流式输出)
9. [配置与避坑指南](#9-配置与避坑指南)

---

## 1. 项目架构与依赖管理

### 知识点：Maven 多模块 + BOM 统一版本

Spring AI 采用 Maven 多模块架构，父 POM 通过 `dependencyManagement` + BOM 统一管理所有依赖版本。

```
spring-ai-parent (父POM, packaging=pom)
├── quick-start      ← 入门：多模型基础调用
├── 02chat-client    ← 进阶：ChatClient + Advisor + Memory
└── 03more           ← 实战：Web端点 + 多平台路由
```

### 伪代码：父 POM 引入 Spring AI BOM

```xml
<!-- 继承 Spring Boot Parent -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.1.0</version>
</parent>

<!-- 模块声明 -->
<modules>
    <module>quick-start</module>
    <module>02chat-client</module>
    <module>03more</module>
</modules>

<!-- BOM 统一版本 -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>2.0.0</version>
            <type>pom</type>
            <scope>import</scope>  <!-- 关键：导入BOM，子模块无需写版本号 -->
        </dependency>
    </dependencies>
</dependencyManagement>
```

**核心理解**：`scope=import` 的 BOM 类型 POM 本质是版本清单，子模块引用时只需 groupId + artifactId，版本由父 POM 统一控制。

---

## 2. ChatModel 基础用法

### 2.1 同步调用 `call()`

**知识点**：`ChatModel` 是 Spring AI 的核心接口，`call(message)` 是阻塞式同步调用，返回完整的文本响应。

```java
// 伪代码：同步调用
@Autowired
private OpenAiChatModel openAiChatModel;

public String ask(String question) {
    // call() 阻塞等待 AI 完整返回
    String answer = openAiChatModel.call(question);
    return answer;
}
// 实际调用：openAiChatModel.call("你好，你叫什么名字？")
```

### 2.2 流式输出 `stream()`

**知识点**：`stream()` 返回 `Flux<String>`，是 Project Reactor 的响应式流，适合打字机效果输出。

```java
// 伪代码：流式输出
@Autowired
private DeepSeekChatModel deepSeekChatModel;

public void askStream(String question) {
    // stream() 返回响应式流，逐字输出
    Flux<String> tokenStream = deepSeekChatModel.stream(question);
    // 订阅流，每收到一个 token 就打印
    tokenStream.toIterable().forEach(token -> System.out.print(token));

    //Flux<String> stream = deepSeekChatModel.stream("hello,what is your name?");
    //stream.toIterable().forEach(System.out::println);
}
// Flux<String>  →  "你好"  →  "，我"  →  "是D"  →  "eep"  →  "Seek"...
```

### 2.3 带选项的调用（ChatOptions）

**知识点**：通过 `XXXChatOptions` 控制模型行为：模型名、温度、最大 Token 数等。

```java
// 伪代码：自定义模型参数
DeepSeekChatOptions options = DeepSeekChatOptions.builder()
    .model("deepseek-v4-flash")    // 指定模型版本
    .maxTokens(100)                 // 最大输出 token 数（控制回复长度）
    .temperature(1.9)               // 温度（0~2，越高越随机/有创意）
    .build();

Prompt prompt = new Prompt("写首诗歌描述清晨", options);
ChatResponse response = chatModel.call(prompt);
String text = response.getResult().getOutput().getText();
```

**参数说明**：
| 参数 | 作用 | 取值 |
|------|------|------|
| `model` | 指定模型名称 | 各平台不同 |
| `temperature` | 控制随机性/创造力 | 0（保守）~ 2（创意） |
| `maxTokens` | 限制回复最大长度 | 正整数 |

---

## 3. ChatClient 高级 API

### 3.1 ChatClient 简介

**知识点**：`ChatClient` 是比 `ChatModel` 更高级的 API，提供流式 Builder 模式调用，支持系统提示词、顾问链、记忆等功能。

```java
// 伪代码：ChatClient 基本用法
@Autowired
private ChatClient.Builder chatClientBuilder;

public String chat(String message) {
    ChatClient chatClient = chatClientBuilder.build();

    String response = chatClient.prompt()  // 开启一次对话
        .user(message)                      // 设置用户消息
        .call()                             // 执行调用（同步）
        .content();                         // 提取文本内容

    return response;
}

// 链式调用等价于：
// ChatModel.call(new UserMessage("hello"))
// 但 ChatClient 支持：system prompt, advisor, memory, stream 等更多功能
```

### 3.2 ChatClient vs ChatModel 对比

| 特性 | ChatModel | ChatClient |
|------|-----------|------------|
| 调用方式 | `call(str)` / `call(prompt)` | `prompt().user(str).call().content()` |
| 系统提示词 | 需要在 Prompt 中手动拼接 | `defaultSystem()` / `.system()` |
| 顾问链 | 不支持 | 内置支持 `defaultAdvisors()` |
| 对话记忆 | 手动管理 | `MessageChatMemoryAdvisor` 一键集成 |
| 流式输出 | `stream() → Flux<String>` | `stream().content() → Flux<String>` |

---

## 4. Prompt 提示词工程

### 4.1 System Prompt（系统提示词）

**知识点**：系统提示词设定 AI 的角色、行为约束和回复格式，是 Prompt Engineering 的核心手段。

```java
// 伪代码：设置系统提示词
ChatClient chatClient = chatClientBuilder
    .defaultSystem("""
        # 角色说明
        你是专业法律顾问AI，仅依据中国大陆现行法律提供咨询。

        # 回复格式
        1. 问题分析
        2. 法律依据
        3. 风险梳理
        4. 解决方案
        """)
    .build();

// defaultSystem() → 所有对话生效
// prompt().system() → 仅当前对话生效，且优先级更高
```

### 4.2 参数化提示词（占位符替换）

**知识点**：`{name}` 占位符 + `.param()` 方法实现提示词模板的参数化填充。

```java
// 伪代码：参数化系统提示词
ChatClient chatClient = chatClientBuilder
    .defaultSystem("当前服务的用户：姓名：{name}，年龄：{age}，性别：{sex}")
    .build();

String reply = chatClient.prompt()
    .system(s -> s
        .param("name", "张三")      // 替换 {name}
        .param("age", 20)           // 替换 {age}
        .param("sex", "男"))        // 替换 {sex}
    .user("你好")
    .call()
    .content();

// 实际发送给模型的 system prompt：
// "当前服务的用户：姓名：张三，年龄：20，性别：男"
```

### 4.3 外部文件加载提示词

**知识点**：将提示词模板放在 `.st`（StringTemplate）文件中，通过 `@Value` 注入 `Resource`，实现提示词与代码分离。

```java
// 伪代码：从 classpath 加载外部提示词文件
@Test
public void testSystemPrompt(
    @Autowired ChatClient.Builder builder,
    @Value("classpath:/files/prompt.st") Resource resource  // 注入外部文件
) {
    ChatClient chatClient = builder
        .defaultSystem(resource)  // 直接用 Resource 作为系统提示词
        .build();
    // ...
}
```

```st
<!-- prompt.st 文件示例 -->
# 角色说明
你是专业法律顾问AI...
当前服务的用户：姓名：{name}，年龄：{age}，性别：{sex}
```

### 4.4 PromptTemplate 编程式模板

**知识点**：`PromptTemplate` 支持自定义分隔符和占位符渲染，适合在代码中动态构建提示词。

```java
// 伪代码：PromptTemplate 用法
PromptTemplate template = PromptTemplate.builder()
    .renderer(StTemplateRenderer.builder()
        .startDelimiterToken('<')   // 自定义起始分隔符
        .endDelimiterToken('>')     // 自定义结束分隔符
        .build())
    .template("告诉我五部<composer>的电影名字")
    .build();

// 渲染：替换 <composer> 为 "John Williams"
String result = template.render(Map.of("composer", "John Williams"));

// 结果："告诉我五部John Williams的电影名字"
```

### 4.5 提示词工程最佳实践（来自 prompt.st）

```
公式：角色设定 + 具体任务 + 限制条件 + 示例参考

1. 指令明确：避免模糊描述，把大模型当小学生
2. 结构化：用 Markdown 标题、列表组织提示词
3. 约束清晰：设置回复格式、禁用规则、免责声明
```

---

## 5. Advisor 顾问链

### 5.1 核心概念

**知识点**：Advisor 是 Spring AI 的拦截器/中间件机制，在请求发送前（`before`）和响应返回后（`after`）对数据进行加工。多个 Advisor 形成责任链。

```
用户请求 → [Advisor1.before] → [Advisor2.before] → ... → 模型调用 → [Advisor2.after] → [Advisor1.after] → 响应
```

### 5.2 内置 Advisor

```java
// 伪代码：使用内置 Advisor
ChatClient chatClient = chatClientBuilder
    .defaultAdvisors(
        new SimpleLoggerAdvisor(),                    // 日志记录（DEBUG级别）
        new SafeGuardAdvisor(List.of("敏感词1", "敏感词2"))  // 安全守卫（拦截敏感词）
    )
    .build();
```

| 内置 Advisor | 作用 |
|--------------|------|
| `SimpleLoggerAdvisor` | 自动记录请求/响应日志 |
| `SafeGuardAdvisor` | 拦截敏感词，拒绝不安全请求 |
| `MessageChatMemoryAdvisor` | 自动注入历史对话上下文 |

### 5.3 自定义 Advisor

**知识点**：实现 `BaseAdvisor` 接口，重写 `before()` / `after()` 方法即可创建自定义顾问。

```java
// 伪代码：自定义 ReReadingAdvisor（重读问题）
public class ReReadingAdvisor implements BaseAdvisor {

    // 模板：将原始问题重复一遍，增强模型理解
    private static final String TEMPLATE = """
        {re2_input_query}
        Read the question again: {re2_input_query}
        """;

    @Override
    public ChatClientRequest before(ChatClientRequest request, AdvisorChain chain) {
        // 1. 获取原始用户输入
        String originalQuestion = request.prompt().getContents();

        // 2. 用模板包裹原始问题（重复提问策略，提升模型注意力）
        String enhancedQuestion = PromptTemplate.builder()
            .template(TEMPLATE).build()
            .render(Map.of("re2_input_query", originalQuestion));

        // 3. 构建修改后的请求（mutate 模式，不修改原对象）
        return request.mutate()
            .prompt(Prompt.builder().content(enhancedQuestion).build())
            .build();
    }

    @Override
    public ChatClientResponse after(ChatClientResponse response, AdvisorChain chain) {
        return response;  // 响应不处理，原样返回
    }

    @Override
    public int getOrder() {
        return 0;  // 执行优先级（值越小越先执行）
    }
}
```

**设计模式要点**：
- `mutate()` 是 Builder 的拷贝变体模式，从已有对象创建修改副本
- `getOrder()` 控制责任链中的执行顺序
- 如果不调用 `chain.next()`，可以中断链路（不发送请求给模型）

### 5.4 Advisor 注册方式

```java
// 方式一：全局默认 Advisors（所有对话都生效）
ChatClient chatClient = builder
    .defaultAdvisors(new SimpleLoggerAdvisor(), new ReReadingAdvisor())
    .build();

// 方式二：当前对话 Advisors（仅本次调用生效）
chatClient.prompt()
    .user("问题")
    .advisors(new ReReadingAdvisor())              // 添加 Advisor 实例
    .advisors(a -> a.param("key", "value"))        // 向 Advisor 传递参数(传递唯一标识码)
  //.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, "xs001"))
    .call()
    .content();
```

---

## 6. Chat Memory 对话记忆

### 6.1 为什么需要 Memory

**问题**：大模型本身是无状态的，每次请求独立，不知道之前对话的内容。

```java
// 无记忆模式：每次请求独立，模型不知道"我"是谁
chatModel.call("我叫张三");  // → "好的张三"
chatModel.call("我叫什么？"); // → "我不知道你的名字"
```

### 6.2 手动拼接记忆（原始方式）

```java
// 伪代码：手动拼接历史消息
ChatMemory memory = MessageWindowChatMemory.builder().build();
String conversationId = "session_001";

// 第一轮：保存用户消息 → 调用模型 → 保存模型回复
memory.add(conversationId, new UserMessage("我叫张三"));
ChatResponse res1 = chatModel.call(new Prompt(memory.get(conversationId)));
memory.add(conversationId, res1.getResult().getOutput());

// 第二轮：先取出历史 → 追加新问题 → 发送 → 保存回复
memory.add(conversationId, new UserMessage("我叫什么？"));
ChatResponse res2 = chatModel.call(new Prompt(memory.get(conversationId)));
memory.add(conversationId, res2.getResult().getOutput());

// get(conversationId) 返回的是 List<Message>，包含所有历史消息
```

**缺点**：每次手动管理 `add/get`，代码冗余。

### 6.3 MessageChatMemoryAdvisor（推荐方式）

**知识点**：`MessageChatMemoryAdvisor` 自动在请求前注入历史消息、响应后保存新消息，实现透明化的记忆管理。

```java
// 伪代码：使用 MessageChatMemoryAdvisor 自动化记忆
// === 配置阶段 ===
@Bean
ChatMemory chatMemory() {
    return MessageWindowChatMemory.builder()
        .maxMessages(10)           // 最多保留最近 10 条消息（滑动窗口）
        .build();
}

// === 初始化 ===
ChatClient chatClient = builder
    .defaultAdvisors(
        MessageChatMemoryAdvisor.builder(chatMemory).build()  // 注入记忆顾问
    )
    .build();

// === 使用阶段（记忆完全自动化） ===
String conversationId = "session_001";

// 第一轮：Advisor 自动注入历史（此时为空）→ 调用 → 自动保存
chatClient.prompt()
    .user("我叫张三")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
    .call().content();

// 第二轮：Advisor 自动注入历史（包含"我叫张三"）→ 模型知道上下文
chatClient.prompt()
    .user("我叫什么？")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
    .call().content();
// → "你叫张三" ✅
```

**核心参数**：
- `CONVERSATION_ID`：对话会话 ID，不同 ID 的记忆相互隔离
- `maxMessages`：滑动窗口大小，超出后自动丢弃最早的消息

### 6.4 三种存储后端对比

#### A. 内存存储（InMemoryChatMemoryRepository）

```java
// 伪代码：默认内存存储，重启丢失
@Bean
ChatMemory chatMemory(ChatMemoryRepository repository) {
    return MessageWindowChatMemory.builder()
        .maxMessages(10)
        .chatMemoryRepository(repository)  // 默认注入 InMemory 实现
        .build();
}
```
- **适用**：开发测试
- **特点**：速度快，重启丢失

#### B. JDBC 存储（MySQL）

```java
// 伪代码：JDBC 持久化记忆
@Bean
ChatMemory chatMemory(JdbcChatMemoryRepository repository) {
    return MessageWindowChatMemory.builder()
        .maxMessages(10)
        .chatMemoryRepository(repository)
        .build();
}
```

**数据库表结构**：
```sql
CREATE TABLE IF NOT EXISTS SPRING_AI_CHAT_MEMORY (
    conversation_id VARCHAR(36) NOT NULL,     -- 会话ID
    content         TEXT NOT NULL,             -- 消息内容
    type            ENUM('USER','ASSISTANT','SYSTEM','TOOL') NOT NULL, -- 消息类型
    timestamp       TIMESTAMP NOT NULL,        -- 时间戳
    sequence_id     BIGINT NOT NULL,           -- 顺序ID
    INDEX idx_cid_ts (conversation_id, timestamp),
    INDEX idx_cid_seq (conversation_id, sequence_id)
);
```

**配置项**：
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/spring_ai_chat_memory
spring.datasource.username=root
spring.datasource.password=xxx
spring.ai.chat.memory.repository.jdbc.initialize-schema=always  # 自动建表
spring.ai.chat.memory.repository.jdbc.schema=classpath:/schema-mysql.sql
```

#### C. Redis 存储

```java
// 伪代码：Redis 持久化记忆
@Bean
RedisChatMemoryRepository redisRepository(
    @Value("${spring.ai.memory.redis.host}") String host,
    @Value("${spring.ai.memory.redis.port}") int port
) {
    return RedisChatMemoryRepository.builder()
        .jedisClient(RedisClient.builder()
            .hostAndPort(host, port)
            .build())
        .initializeSchema(true)  // 自动创建 RediSearch 全文索引
        .build();
}

@Bean
ChatMemory chatMemory(RedisChatMemoryRepository repo) {
    return MessageWindowChatMemory.builder()
        .maxMessages(10)
        .chatMemoryRepository(repo)
        .build();
}
```

**对比总结**：

| 存储方式 | 重启后数据 | 性能 | 适用场景 |
|----------|-----------|------|----------|
| 内存 | 丢失 | 最快 | 开发/测试 |
| JDBC/MySQL | 保留 | 中 | 单机生产 |
| Redis | 保留 | 高 | 分布式/高并发 |

### 6.5 不同 conversationId 的隔离性

```java
// 伪代码：不同会话ID的记忆相互隔离
// 会话 A
chatClient.prompt().user("我叫张三")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, "session_A"))
    .call().content();

// 会话 B（不知道张三）
chatClient.prompt().user("我叫什么？")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, "session_B"))
    .call().content();
// → "我不知道你的名字"（因为 session_B 没有"我叫张三"的记录）
```

---

## 7. 多模型平台路由

### 7.1 知识点：统一入口 + 运行时切换模型

```java
// 伪代码：多平台 ChatModel 统一路由
@RestController
public class ChatController {

    // 平台注册表：key=平台名，value=对应的ChatModel实现
    private final Map<String, ChatModel> platforms = new HashMap<>();

    public ChatController(
        DashScopeChatModel dashScope,   // 阿里百炼
        OpenAiChatModel openAi,         // OpenAI/兼容模式
        OllamaChatModel ollama          // 本地Ollama
    ) {
        platforms.put("dashscope", dashScope);
        platforms.put("openai", openAi);
        platforms.put("ollama", ollama);
    }

    @GetMapping("/chat")
    public Flux<String> chat(@RequestParam String message) {
        String platform = config.getPlatform();  // 从配置读取当前平台
        ChatModel model = platforms.get(platform);
        ChatClient client = ChatClient.builder(model).build();

        return client.prompt()
            .user(message)
            .stream()     // 流式返回
            .content();
    }
}
```

**设计思想**：策略模式 —— 不同 `ChatModel` 实现同一接口，运行时根据配置选择具体实现。

### 7.2 @ConfigurationProperties 配置绑定

```java
// 伪代码：将配置文件映射为 Java 对象
@ConfigurationProperties("spring.ai.config")  // 前缀
@Component
@Data
@Builder
public class AIConfig {
    private String model;        // spring.ai.config.model
    private String platform;     // spring.ai.config.platform
    private Double temperature;   // spring.ai.config.temperature
}
```

```properties
# 配置文件
spring.ai.config.model=qwen-plus
spring.ai.config.platform=openai
spring.ai.config.temperature=0.7
```

---

## 8. 流式输出

### 知识点：Flux 响应式流

```java
// 伪代码：三种流式输出方式

// 方式一：ChatModel.stream() → Flux<String>
Flux<String> flux = chatModel.stream("讲个笑话");
flux.toIterable().forEach(System.out::println);

// 方式二：ChatClient.stream() → Flux<String>
Flux<String> flux = chatClient.prompt()
    .user("讲个笑话")
    .stream()
    .content();

// 方式三：在 @RestController 中直接返回 Flux（SSE 推送）
@GetMapping("/chat")
public Flux<String> chat(@RequestParam String message) {
    return chatClient.prompt()
        .user(message)
        .stream()
        .content();  // 浏览器收到 Server-Sent Events 流
}
```

**核心理解**：
- `Flux<String>` 是 Project Reactor 的 0..N 元素异步流
- 每个 `String` 是一个 token（词元），逐词推送
- 在 Web 环境下自动转 SSE，适合打字机效果

---

## 9. 配置与避坑指南

### 9.1 Spring AI 支持的模型平台

```properties
# ===== DeepSeek =====
spring.ai.deepseek.api-key=${DEEPSEEK_API_KEY}
spring.ai.deepseek.base-url=https://api.deepseek.com
spring.ai.deepseek.chat.options.model=deepseek-chat

# ===== OpenAI 官方 =====
spring.ai.openai.api-key=${OPENAI_API_KEY}
spring.ai.openai.base-url=https://api.openai.com
spring.ai.openai.chat.options.model=gpt-4o

# ===== OpenAI 兼容模式（百炼通义千问） =====
# 关键：通过 base-url 指向百炼兼容端点，绕过 DashScope 兼容性问题
spring.ai.openai.api-key=${DASH_API_KEY}
spring.ai.openai.base-url=https://dashscope.aliyuncs.com/compatible-mode/v1
spring.ai.openai.chat.options.model=qwen-plus

# ===== Ollama 本地模型 =====
spring.ai.ollama.chat.model=glm-5.2
# base-url 默认 http://localhost:11434

# ===== 阿里百炼 DashScope（原生） =====
spring.ai.dashscope.api-key=${DASH_API_KEY}
spring.ai.dashscope.chat.options.model=qwen-plus
```

### 9.2 排除不兼容的自动配置

```properties
# DashScope M1.1 版本与 Spring AI 2.0.0 GA 的 Jackson 版本冲突
# 必须手动排除所有 DashScope 自动配置类
spring.autoconfigure.exclude=\
  com.alibaba.cloud.ai.autoconfigure.dashscope.DashScopeChatAutoConfiguration,\
  com.alibaba.cloud.ai.autoconfigure.dashscope.DashScopeImageAutoConfiguration,\
  ...
```

### 9.3 禁用不需要的模型能力

```properties
# 如果只需要 Chat 功能，禁用其他以减少启动时的连接尝试
spring.ai.model.image=none
spring.ai.model.audio.speech=none
spring.ai.model.audio.transcription=none
spring.ai.model.embedding=none
spring.ai.model.moderation=none
```

### 9.4 OOM 避免：Surefire 插件 JVM 参数

```xml
<!-- 测试时设置合理 JVM 内存，避免 OOM -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <argLine>-Xmx1024m -Xms512m -XX:MaxMetaspaceSize=256m</argLine>
        <forkCount>1</forkCount>
    </configuration>
</plugin>
```

### 9.5 Ollama 多模态（图生文）

```java
// 伪代码：Ollama 多模态识别图片
var imageResource = new ClassPathResource("image.jpg");
var options = OllamaChatOptions.builder()
    .model("gemma3")  // 需要支持视觉的模型
    .build();
var media = new Media(MimeTypeUtils.IMAGE_JPEG, imageResource);

ChatResponse response = ollamaChatModel.call(
    new Prompt(
        UserMessage.builder()
            .text("识别图片内容")
            .media(media)         // 附加图片
            .build(),
        options
    )
);
// 核心：Media 对象封装图片资源，通过 UserMessage 一并发送
```

---

## 核心类关系总览

```
Spring AI 核心类层次

ChatModel (接口)
├── OpenAiChatModel      → OpenAI API / 兼容模式(百炼)
├── DeepSeekChatModel    → DeepSeek API
├── OllamaChatModel      → Ollama 本地模型
└── DashScopeChatModel   → 阿里百炼原生

ChatModel 顶层调用:
  .call(message) → String
  .call(Prompt)  → ChatResponse
  .stream(message) → Flux<String>

ChatClient (高级封装)
  .prompt().user().call().content()
  .prompt().user().stream().content()
  + defaultSystem() 系统提示词
  + defaultAdvisors() 顾问链
  + Memory 集成

Advisor (责任链)
  BaseAdvisor: before() + after()
  ├── SimpleLoggerAdvisor
  ├── SafeGuardAdvisor
  ├── MessageChatMemoryAdvisor → ChatMemory
  └── ReReadingAdvisor (自定义)

ChatMemory (对话记忆)
  MessageWindowChatMemory (滑动窗口)
  ├── InMemoryChatMemoryRepository (默认)
  ├── JdbcChatMemoryRepository (MySQL)
  └── RedisChatMemoryRepository (Redis)
```

---

## 学习路径建议

| 阶段 | 模块 | 重点 |
|------|------|------|
| 入门 | quick-start | 理解 ChatModel 接口、同步/流式调用、不同平台切换 |
| 进阶 | 02chat-client | ChatClient API、Prompt 工程、Advisor、Memory |
| 实战 | 03more | Web 端点暴露、多平台路由、配置绑定 |
| 扩展 | - | Function Calling、RAG、Embedding、ETL Pipeline |



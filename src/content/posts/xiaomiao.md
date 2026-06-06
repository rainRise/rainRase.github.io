---
title: xiaomiaoVirtual
published: 2026-06-06
description: 'xiaomiaoVirtual全链路项目知识点总结'
image: '/assets/desktop-banner/17.jpeg'
tags: [自主学习]
category: '知识点'
draft: false
lang: 'zh-CN'
---

# xiaomiaoVirtual 项目知识点总结
## 一、项目整体定位
三合一项目：**QQ机器人(躯体) + Vtuber虚拟形象(肉身外观) + AI Agent大脑(思考中枢)**，拆分为3大独立子项目；
**核心准则：QQ指令类功能本地运行，全平台AI闲聊统一调用xiaomiaoAgent，全局共用会话记忆**。

|模块|代号|角色比喻|技术栈|核心职责|
| ---- | ---- | ---- | ---- | ---- |
|QQ机器人|xiaomiao|躯体、消息接入与业务执行者|Python+NapCat+OneBot+HyperBot|对接QQ消息、区分本地指令/AI对话、内置`desktop_bridge(5519)`桥接服务、封装请求转发AI到Agent|
|虚拟形象表现层|xiaomiaobot|虚拟人物皮囊展示层|Vue+TS+Electron+Live2D+VRM+TTS|拆分`stage-web(网页聊天)`、`stage-tamagotchi(Electron桌面Vtuber)`；只负责消息输入、聊天展示、形象渲染、TTS语音、口型同步，无任何AI运算逻辑|
|AI智能核心|xiaomiaoAgent|项目大脑（内部包名nanobot）|Python|对接第三方LLM、会话/长期记忆管理、AgentLoop任务循环、MCP/Shell/Cron/联网搜索等工具调用、提供8900 OpenAI兼容API、8765 WebSocket网关、5174可视化WebUI调试后台|

> 全局固定统一会话ID：`xiaomiao-unified`，QQ/网页/桌面/WebUI四方聊天上下文互通，不会会话割裂。

## 二、关键端口汇总
|端口|所属服务|通信方式|作用说明|
| ---- | ---- | ---- | ---- |
|5004|NapCat OneBot|WebSocket|NapCat监听端口，QQ原始消息转为OneBot标准JSON后由此推送至xiaomiao|
|5519|desktop_bridge|HTTP|本地OpenAI兼容桥：①为stage-web提供统一AI调用网关；②全局内存缓存所有AI回复文本，作为Vtuber数据源仓库（内存存储，进程重启缓存清空）|
|8900|xiaomiaoAgent OpenAI API|HTTP|全项目AI统一落地接口，QQ/网页/WebUI最终AI请求全部指向该端口|
|8765|xiaomiaoAgent Gateway|WebSocket|WebUI专属长连接网关，调试面板直连Agent内核，绕过5519桥|
|5174|xiaomiaoAgent WebUI|网页访问|AI配置后台+在线调试面板，支持修改参数、对话测试、mirror配置同步|
|5175|stage-web|HTTP|普通用户浏览器聊天网页|

## 三、三大消息完整链路
### 1、stage-web 网页端聊天链路
```
用户网页输入文字/语音转文字
→前端`xiaomiao-bridge.ts`以标准OpenAI格式 HTTP POST → 127.0.0.1:5519/v1/chat/completions
→desktop_bridge.py接收请求 → agent_backend.py统一封装 → HTTP请求8900 AgentAPI
→xiaomiaoAgent → 转发至第三方OpenAI兼容模型中转站获取大模型结果
→AI结果原路返回网页渲染聊天记录，同时存入5519 bridge内存state
→stage-tamagotchi桌面轮询读取bridge状态：文本→TTS合成音频→Live2D/VRM加载+口型同步+界面字幕展示
```
> 硬性约束：stage-web**禁止直连8900**，必须经过5519 bridge；bridge进程异常则网页直接返回报错信息。

### 2、QQ群/私聊消息链路（NapCat→HyperBot→main.py）
```
QQ客户端消息→本地NTQQ进程→NapCat捕获原生QQ私有协议
→NapCat自动转换成OneBot11标准JSON报文 → WebSocket:5004
→HyperBot自动解析OneBot JSON、封装event事件对象
→xiaomiao/main.py通过@bot.on_group_msg()接收消息，分支拆分：
①本地指令分支：#生图、撤回、群权限管理、配置修改等 → Python本地代码直接执行，**不走bridge、不走Agent、不消耗大模型**
②AI闲聊分支：main.py调用agent_backend.py → 直接HTTP请求8900 Agent，不经过5519请求链路
→Agent返回AI回复：
  1.HyperBot+NapCat原路推送消息发送到QQ群/私聊
  2.回复文本写入5519 bridge内存缓存，供给桌面Vtuber读取播报
```
> 关键误区：QQ发起AI请求**不经过5519**，仅最终AI结果落地存入bridge。

### 3、Agent WebUI后台链路（开发调试专用，普通用户无权限）
WebUI两大功能：**在线对话调试 + 全局配置修改**
```
浏览器访问5174 → WebSocket长连接8765 Agent Gateway → xiaomiaoAgent内核，固定chat_id=xiaomiao-unified
1.在线发消息调试：
  关闭mirror：对话仅留存Agent内部，不推送bridge，QQ/网页/桌面无变化（纯隔离调试）
  开启mirror：Agent自动POST事件`http://127.0.0.1:5519/v1/xiaomiao/events`，对话抄送存入bridge，全平台同步消息、Vtuber同步播报
2.修改人设/模型/记忆开关等配置：配置通过mirror镜像同步至5519 bridge，QQ、stage-web后续AI自动加载新配置
```
> 使用场景：改Prompt自测、线上AI异常复现排错、新工具能力验收、手动干预全局会话上下文。

## 四、核心源码文件分工
### 1.xiaomiao（QQ机器人目录）
- `main.py`：项目主入口，监听OneBot消息、区分命令/AI逻辑、启动desktop_bridge桥接服务
- `desktop_bridge.py`：5519桥接实现代码，OpenAI协议转发+全平台AI结果内存缓存
- `agent_backend.py`：统一AI请求封装层，全端调用8900的统一工具类
- `config.json`：QQ连接配置、内置人设配置；模型相关配置统一放在项目根目录`config.json`

### 2.xiaomiaobot（Vtuber前后端目录）
- `apps/stage-web`：用户聊天网页代码，前端固定对接5519
- `apps/stage-tamagotchi`：Electron桌面客户端源码，**只读取bridge数据，不主动发起AI请求**
- 配套组件：Lipsync口型驱动、Live2D/VRM模型渲染、TTS语音合成相关包

### 3.xiaomiaoAgent（AI大脑nanobot目录）
- `nanobot/agent/loop.py/runner.py`：Agent主循环、LLM调度、工具调用执行逻辑
- `nanobot/agent/memory.py`：会话短期记忆+长期归档记忆管理
- `nanobot/agent/tools/`：Shell、MCP、Cron、联网搜索、Subagent等工具集
- `webui/`：React+Vite开发的后台调试面板前端代码

## 五、根目录config.json配置规范
```json
{
  "nanobot": {
    "provider": "custom",
    "model": "模型名称",
    "providers": {
      "custom": {
        "apiKey": "第三方中转密钥",
        "baseUrl": "第三方/v1地址（结尾不能拼接/chat/completions）"
      }
    }
  },
  "nanobot_agent": {
    "enabled": true,
    "base_url": "http://127.0.0.1:8900/v1/chat/completions",
    "model": "",
    "session_id": "xiaomiao-unified",
    "timeout_seconds": 30
  }
}
```
1. `nanobot`：对接第三方大模型中转服务；
2. `nanobot_agent`：xiaomiao访问本机8900 Agent的固定配置；
3. 修改配置后**必须重启xiaomiaoAgent + xiaomiao**，新参数全平台生效。

## 六、启动脚本规则与启动方式
### 1、一键全量启动（Windows）
```powershell
cd F:\xiaomiaoVirtual
start-all.cmd
```
**串行启动顺序（前置服务异常则终止后续所有启动）**：
NapCat(5004) → xiaomiaoAgent API(8900) → Agent Gateway(8765) → xiaomiao+bridge(5519) → stage-web(5175) → Agent WebUI(5174)
- NapCat特例：检测5004端口已有正常登录NapCat进程，**直接复用，不再重启QQ与NapCat**；
- 其余端口(5519/8900/5174等)被旧进程占用：脚本打印占用PID并直接退出（无法将旧进程挂载新终端）；
- 脚本自动注入环境变量：`NO_PROXY=127.0.0.1,localhost,::1`，避免OneBot本地WebSocket被系统代理劫持；
- 校验模式：`start-all.cmd --check`，仅检查端口、依赖、服务健康度，不拉起任何程序窗口。

### 2、分步手动启动
1. 启动AI大脑：激活conda环境 → `python -m xiaomiao_agent serve --config 配置文件路径`（启动8900+8765+5174 WebUI）
2. 启动QQ机器人：提前运行NapCat，进入xiaomiao目录 → `python main.py`（启动5519 bridge+QQ消息监听）
3. 启动Vtuber前端：进入xiaomiaobot执行pnpm依赖安装，分别启动stage-web、stage-tamagotchi桌面端

## 七、项目故障边界规则
1. bridge(5519)宕机：stage-web无法发送AI对话、桌面Vtuber无播报内容；但QQ本地指令功能正常运行、QQ闲聊AI可正常回复QQ消息；
2. Agent(8900)宕机：全平台AI闲聊失效（QQ/网页/WebUI全部不能AI对话），QQ本地命令不受影响；
3. 全局`xiaomiao-unified`会话统一，WebUI手动聊天可直接干涉QQ、网页后续AI对话逻辑。

## 八、项目全量功能清单
### 业务功能
1. QQ私聊/群聊接入、群权限管控、定时群发、AI图文生成、角色人设一键切换（女友/姐姐/程序员等）
2. Web网页聊天 + Electron桌面Vtuber：Live2D/VRM角色渲染、文本转TTS、音频驱动自动口型同步、实时字幕展示
### Agent底层能力
1. 多轮上下文会话、分层长期记忆归档
2. 内置工具链：联网搜索、系统Shell调用、定时Cron任务、文件读写、MCP协议、子智能体Subagent调度
3. OpenAI兼容本地桥架构，无缝替换任意合规OpenAI格式大模型中转接口

## 九、项目目录结构
```
xiaomiaoVirtual/
├── xiaomiao/       # QQ机器人 + main.py + desktop_bridge + agent_backend
├── xiaomiaobot/    # stage-web网页、stage-tamagotchi Electron桌面Vtuber
├── xiaomiaoAgent/  # nanobot AI内核 + Gateway + WebUI后台
├── docs/           # 项目文档、启动说明、迭代规划
├── test/           # 项目统一测试用例
├── README.md
└── TECHNICAL.md    # 深度技术架构文档
```
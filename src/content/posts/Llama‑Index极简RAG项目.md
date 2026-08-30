---
title: Llama-Index极简RAG项目
published: 2026-08-30
description: 'LangChain-RAG'
image: '/assets/desktop-banner/19.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# Llama‑Index 极简 RAG 实战：本地 Markdown 文档问答

```
# Llama‑Index 极简RAG实战：本地Markdown文档问答

## 📌项目简介
这份代码使用 **Llama‑Index** 框架搭建轻量化RAG问答程序。相较于LangChain手动分步实现，Llama‑Index做了更高程度的封装：自动完成文档分块、文本向量化、构建索引对象，再由索引组装一键可用的查询引擎，一行代码即可完成检索+大模型问答的完整流程。

## 1.导入依赖库并加载环境变量
导入Llama‑Index核心组件、OpenAI兼容大模型接口、HuggingFace嵌入模型。`load_dotenv()`读取`.env`文件，安全存放API密钥；同时预留国内Hugging‑Face镜像配置，解决模型下载失败问题。
```python
import os
# os.environ['HF_ENDPOINT']='https://hf-mirror.com'
from dotenv import load_dotenv
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings 
from llama_index.llms.openai_like import OpenAILike
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

load_dotenv()
```

## 2. 全局配置大语言模型 LLM

通过`Settings.llm`设置全局生效的大模型。使用中转接口调用`glm‑4.7‑flash‑free`；`is_chat_model=True`声明该模型为对话类型。代码注释保留 DeepSeek 模型作为备选，可以快速切换。

```
Settings.llm = OpenAILike(
    model="glm-4.7-flash-free",
    api_key=os.getenv("DEEPSEEK_API_KEY"),
    api_base="https://aihubmix.com/v1",
    is_chat_model=True
)
# Settings.llm = OpenAI(
#     model="deepseek-chat",
#     api_key=os.getenv("DEEPSEEK_API_KEY"),
#     api_base="https://api.deepseek.com"
# )
```

## 3. 全局配置嵌入模型（文本转向量）

`Settings.embed_model` 设置全局嵌入模型，选用中文效果优秀的开源模型`BAAI/bge-small-zh-v1.5`。后续构建索引时框架会自动使用该模型完成文本向量化。

```
# 使用 HuggingFace嵌入模型
Settings.embed_model = HuggingFaceEmbedding("BAAI/bge-small-zh-v1.5")
```

## 4. 读取本地 Markdown 文档

`SimpleDirectoryReader`原本用于读取一整个文件夹，传入`input_files`参数可以指定读取一个或多个单独文件。调用`load_data()`读取磁盘上的 md 文件，返回 Llama‑Index 标准`Document`对象列表，并不是原始字符串。

```
# 把单篇md文档内容提取出来
# `SimpleDirectoryReader` 本意是**读取目录**；
# 传入`input_files`是指定读取**指定单个/多个文件**；
# 返回的不是原始md字符串，是**`Document`对象列表**，不是直接提取纯文本。
docs = SimpleDirectoryReader(input_files=["../../data/C1/markdown/easy-rl-chapter1.md"]).load_data()
```

## 5. 构建向量索引对象

`VectorStoreIndex.from_documents(docs)`这一步内部自动完成整套流程：文档自动分块、调用嵌入模型生成向量、存入内存向量库、构建检索索引，最后返回打包完成的索引对象`index`。

```
# 文档分块 → 调用 embed_model 向量化 → 存入内存向量库，生成索引对象
index = VectorStoreIndex.from_documents(docs)
```

## 6. 组装 RAG 查询引擎

调用索引对象的`as_query_engine()`方法，基于已经建好的索引组装一条完整的 RAG 问答流水线（查询引擎对象）。此时只是提前装配好工具，还没有传入用户查询问题。

```
# 基于索引，直接组装出RAG查询引擎对象，不是“和查询内容关联”，此时还没有传入任何query问题。
query_engine = index.as_query_engine()
```

## 7. 查看内置提示词并执行问答

打印查询引擎内部默认使用的提示词模板；调用`.query()`传入用户问题，引擎内部自动执行：问题向量化‑相似度检索‑上下文拼接‑大模型调用，返回完整的 Response 对象。如需仅获取回答文本，读取`.response`属性。

```
# 打印内置提示词
print(query_engine.get_prompts())
# 打印完整Response对象，带元数据、source_nodes（来源块）
# 想要只输出回答文本，需要：`print(query_engine.query("文中举了哪些例子?").response)`
print(query_engine.query("文中举了哪些例子?"))
```

---

## 整体流程总结

1. 文档读取：加载本地 Markdown 文件转为 Document 对象
2. 全局模型配置：一次性设置好 LLM 与嵌入模型
3. 创建索引：框架自动分块、向量化，生成索引对象
4. 生成查询引擎：装配完整 RAG 自动化流水线
5. 问答执行：一行代码完成检索增强生成问答
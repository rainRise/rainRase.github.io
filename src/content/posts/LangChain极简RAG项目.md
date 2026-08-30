---
title: LangChain极简RAG项目
published: 2026-08-30
description: 'LangChain-RAG'
image: '/assets/desktop-banner/18.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

LangChain 极简 RAG 实战：本地 Markdown 文档问答
一、项目简介
本文实现一套最简可落地的本地 RAG 问答系统，不依赖外部向量数据库，直接使用 LangChain + 内存向量库，对本地 Markdown 文档进行：文档加载 → 文本分块 → 嵌入向量化 → 向量存储 → 相似度检索 → LLM 问答生成。
二、整体流程总览
读取本地 MD 文件 → 转为 Document 对象 → 文本分块 → BGE 中文嵌入模型生成向量 → InMemory 内存向量库存向量 → 用户问题检索 Top3 片段 → 拼接上下文 → 大模型生成答案

---
三、逐行代码实战讲解
1. 导入依赖、加载环境变量
导入所有需要的 LangChain 工具、嵌入模型、向量库、大模型接口，同时加载本地 env 环境变量，隐藏 API 密钥，保证代码安全。同时预留国内 HF 镜像地址，解决模型下载失败问题。
import os
# hugging face镜像设置，国内环境可开启
# os.environ['HF_ENDPOINT'] = 'https://hf-mirror.com'
from dotenv import load_dotenv
from langchain_community.document_loaders import UnstructuredMarkdownLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

# 加载.env配置
load_dotenv()
2. 加载本地 Markdown 文档
指定本地 md 文件路径，使用 UnstructuredMarkdownLoader 实例化加载器，再通过 .load() 读取磁盘文件，将原生 markdown 文件转为 LangChain 标准 Document 结构化文档对象。
markdown_path = "../../data/C1/markdown/easy-rl-chapter1.md"

# 创建加载器 & 读取文档
loader = UnstructuredMarkdownLoader(markdown_path)
docs = loader.load()
3. 文档递归分块处理
大文档无法直接向量化检索，需要切割。使用递归字符分割器，设置块大小与重叠长度。chunk_overlap 可以避免上下文被截断、保证语义连贯。最终输出切割后的文本块列表 chunks。
# 文本分块参数配置
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=200
)

# 执行文档分割
chunks = text_splitter.split_documents(docs)
4. 初始化中文嵌入模型（文本转向量）
使用开源中文效果最优的 BGE 向量模型 bge-small-zh-v1.5，创建嵌入模型实例。开启向量归一化，适配后续相似度计算，全程本地 CPU 推理，无需联网计算向量。
# 初始化中文嵌入模型
embeddings = HuggingFaceEmbeddings(
    model_name="BAAI/bge-small-zh-v1.5",
    model_kwargs={'device': 'cpu'},
    encode_kwargs={'normalize_embeddings': True}
)
5. 构建内存向量库、自动向量化入库
使用 InMemoryVectorStore 内存向量数据库，无需部署服务。将嵌入模型绑定给向量库，调用 add_documents 传入文本块，向量库会自动调用嵌入模型、完成文本转向量、保存向量映射关系。
# 初始化内存向量库
vectorstore = InMemoryVectorStore(embeddings)

# 文本自动向量化并入库
vectorstore.add_documents(chunks)
6. 自定义 RAG 问答提示词模板
约束大模型回答规则：只能基于检索到的上下文回答，禁止幻觉。无相关信息时统一兜底回复，保证回答严谨可控。
# 构建Prompt模板
prompt = ChatPromptTemplate.from_template("""请根据下面提供的上下文信息来回答问题。
请确保你的回答完全基于这些上下文。
如果上下文中没有足够的信息来回答问题，请直接告知：“抱歉，我无法根据提供的上下文找到相关信息来回答此问题。”
上下文:
{context}
问题: {question}
回答:"""
)
7. 初始化大语言模型 LLM
利用 LangChain 的 OpenAI 兼容接口，调用阿里通义千问模型，读取环境变量密钥，温度设置为 0，保证回答稳定、精准、无随机发散。同时预留 DeepSeek、AIHubmix 多模型切换注释。
# 配置大语言模型
llm = ChatOpenAI(
    model="qwen3.7-plus",  
    api_key=os.getenv("DASHSCOPE_API_KEY"), 
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1", 
    temperature=0,
)

# 备用DeepSeek模型配置
# llm = ChatOpenAI(
#   model="deepseek-chat",
#   temperature=0.7,
#   max_tokens=4096,
#   api_key=os.getenv("DEEPSEEK_API_KEY"),
#   base_url="https://api.deepseek.com"
# )
8. 向量相似度检索，召回相关文档
定义用户提问，调用 similarity_search，自动将问题转为向量，在向量库中匹配最相似的 Top3 文本片段，完成 RAG 的「检索」环节。
# 用户查询问题
question = "文中举了哪些例子？"

# 相似度检索，召回top3
retrieved_docs = vectorstore.similarity_search(question, k=3)
9. 拼接上下文 + 调用大模型生成答案
将检索到的多条文本片段拼接为完整上下文，填充进 Prompt 模板，调用 LLM 推理生成最终答案并打印结果。
# 拼接检索到的上下文
docs_content = "\n\n".join(doc.page_content for doc in retrieved_docs)

# 传入模板、生成回答
answer = llm.invoke(prompt.format(question=question, context=docs_content))

# 输出最终结果
print(answer.content)

---
四、核心流程总结
- 加载阶段：本地文件 → LangChain Document 结构化数据
- 预处理阶段：长文档切块，解决上下文过长、语义稀释问题
- 向量化阶段：BGE 模型将文本转为语义向量
- 存储阶段：InMemory 内存向量库轻量存储，无需部署服务
- 检索阶段：问题向量匹配文档向量，召回相似上下文
- 生成阶段：LLM 基于真实文档内容生成答案，杜绝幻觉
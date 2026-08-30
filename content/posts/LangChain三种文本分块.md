---
title: LangChain三种文本分块
published: 2026-08-30
description: 'LangChain三种文本分块'
image: '/assets/desktop-banner/21.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# LangChain三种文本分块方案对比实战
## 📌项目简介
在RAG知识库开发流程中，文档加载完成后需要将长文本切割成小块（Chunk），再转为向量存入数据库。本文依次演示三种主流分块策略：**固定字符分块、递归字符分块、语义分块**，使用同一个`蜂医.txt`文档进行对比实验。

## 前置：加载本地TXT文档
三种分块方案都需要先加载文档，`TextLoader`读取磁盘txt文件，返回LangChain的`Document`文档对象。
```python
from langchain_community.document_loaders import TextLoader
# 加载文档
loader = TextLoader("../../data/C2/txt/蜂医.txt", encoding="utf-8")
docs = loader.load()
```

## 一、CharacterTextSplitter 固定大小分块
最简单粗暴的分块方式，直接按照字符长度硬切割文本。
- `chunk_size=200`：每个文本块最大字符长度
- `chunk_overlap=10`：相邻块重叠10个字符，防止上下文丢失
缺点：很容易从句子中间切开，破坏语义完整性。
```python
from langchain.text_splitter import CharacterTextSplitter

# 初始化固定大小分块器
text_splitter = CharacterTextSplitter(
    chunk_size=200,    # 每个块的大小
    chunk_overlap=10   # 块之间的重叠大小
)
# 执行分块
chunks = text_splitter.split_documents(docs)
# 打印结果
print(f"文本被切分为 {len(chunks)} 个块。\n")
print("--- 前5个块内容示例 ---")
for i, chunk in enumerate(chunks[:5]):
    print("=" * 60)
    # chunk 是一个 Document 对象，需要访问它的 .page_content 属性来获取文本
    print(f'块 {i+1} (长度: {len(chunk.page_content)}): "{chunk.page_content}"')
```

## 二、RecursiveCharacterTextSplitter 递归字符分块（推荐）
工业界最常用方案，**按优先级依次尝试分隔符**，优先从段落、换行、句号、逗号处切割，尽可能保证句子完整。
`separators=["\n\n", "\n", "。", "，", " ", ""]` 代表分割优先级顺序：先尝试双换行，不行再换行，再中文句号、逗号，最后直接硬切。
```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    # 针对中英文混合文本，定义一个更全面的分隔符列表
    separators=["\n\n", "\n", "。", "，", " ", ""], # 按顺序尝试分割
    chunk_size=200,
    chunk_overlap=10
)
chunks = text_splitter.split_documents(docs)
print(f"文本被切分为 {len(chunks)} 个块。\n")
print("--- 前5个块内容示例 ---")
for i, chunk in enumerate(chunks[:5]):
    print("=" * 60)
    print(f'块 {i+1} (长度: {len(chunk.page_content)}): "{chunk.page_content}"')
```

## 三、SemanticChunker 语义分块（智能语义切割）
不依靠字符长度切割，**借助Embedding嵌入模型，自动识别语义边界**。语义发生明显变化时，才断开生成新块。
- 使用`BAAI/bge-small-zh-v1.5`中文向量模型计算文本向量
- `breakpoint_threshold_type="percentile"`：百分位法判定语义分割点
优点：语义关联性最强；缺点：速度最慢，需要加载嵌入模型。
```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_community.embeddings import HuggingFaceEmbeddings

# 加载中文嵌入模型
embeddings = HuggingFaceEmbeddings(
    model_name="BAAI/bge-small-zh-v1.5",
    model_kwargs={'device': 'cpu'},
    encode_kwargs={'normalize_embeddings': True}
)
# 初始化 SemanticChunker
text_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile" # 也可以是 "standard_deviation", "interquartile", "gradient"
)
docs = text_splitter.split_documents(docs)
print(f"文本被切分为 {len(docs)} 个块。\n")
print("--- 前2个块内容示例 ---")
for i, chunk in enumerate(docs[:2]):
    print("=" * 60)
    print(f'块 {i+1} (长度: {len(chunk.page_content)}):\n"{chunk.page_content}"')
```

---
## 完整合并源码（一次性运行）
```python
from langchain.text_splitter import CharacterTextSplitter
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_experimental.text_splitter import SemanticChunker
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.document_loaders import TextLoader

# 1.加载文档
loader = TextLoader("../../data/C2/txt/蜂医.txt", encoding="utf-8")
docs = loader.load()

print("======== CharacterTextSplitter 固定字符分块 ========")
text_splitter = CharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=10
)
chunks = text_splitter.split_documents(docs)
print(f"文本被切分为 {len(chunks)} 个块。\n")
print("--- 前5个块内容示例 ---")
for i, chunk in enumerate(chunks[:5]):
    print("=" * 60)
    print(f'块 {i+1} (长度: {len(chunk.page_content)}): "{chunk.page_content}"')


print("\n======== RecursiveCharacterTextSplitter 递归分块 ========")
text_splitter = RecursiveCharacterTextSplitter(
    separators=["\n\n", "\n", "。", "，", " ", ""],
    chunk_size=200,
    chunk_overlap=10
)
chunks = text_splitter.split_documents(docs)
print(f"文本被切分为 {len(chunks)} 个块。\n")
print("--- 前5个块内容示例 ---")
for i, chunk in enumerate(chunks[:5]):
    print("=" * 60)
    print(f'块 {i+1} (长度: {len(chunk.page_content)}): "{chunk.page_content}"')


print("\n======== SemanticChunker 语义分块 ========")
embeddings = HuggingFaceEmbeddings(
    model_name="BAAI/bge-small-zh-v1.5",
    model_kwargs={'device': 'cpu'},
    encode_kwargs={'normalize_embeddings': True}
)
text_splitter = SemanticChunker(
    embeddings,
    breakpoint_threshold_type="percentile"
)
docs = text_splitter.split_documents(docs)
print(f"文本被切分为 {len(docs)} 个块。\n")
print("--- 前2个块内容示例 ---")
for i, chunk in enumerate(docs[:2]):
    print("=" * 60)
    print(f'块 {i+1} (长度: {len(chunk.page_content)}):\n"{chunk.page_content}"')
```

## 三种分块方案对比总结
|分块器|分割原理|优点|缺点|适用场景|
|---|---|---|---|---|
|CharacterTextSplitter|纯字符长度硬切|速度最快，配置简单|极易切断句子语义|测试、简短文本|
|RecursiveCharacterTextSplitter|按分隔符优先级递归切割|兼顾速度与语义，RAG首选|只能识别标点符号边界|绝大多数知识库项目|
|SemanticChunker|向量相似度检测语义边界|块内语义高度统一|速度慢，消耗算力|长文档、主题跨度大的材料|

> 全选整篇内容复制，保存后缀为`.md`即可直接发布博客。
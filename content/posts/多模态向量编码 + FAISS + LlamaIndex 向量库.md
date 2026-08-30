---
title: 多模态向量编码 + FAISS + LlamaIndex 向量库
published: 2026-08-30
description: '多模态向量编码 + FAISS + LlamaIndex 向量库'
image: '/assets/desktop-banner/22.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# 多模态向量编码 + FAISS + LlamaIndex向量库实战
## 📌项目简介
本篇依次演示三大部分实验：
1. **Visual‑BGE多模态嵌入**：对文本、图片、图文组合生成向量，计算两两相似度，实现图文跨模态检索；
2. **LangChain + FAISS向量数据库**：构建、持久化、加载索引，完成文本相似度检索；
3. **LlamaIndex向量索引**：两种使用方式，创建本地索引、加载索引并执行检索查询。

## 一、Visual‑BGE 多模态向量生成与相似度计算
Visual‑BGE 是图文多模态向量模型，`encode()`方法支持传入纯文本、纯图片、文本+图片组合，生成统一维度的向量。向量之间使用矩阵点积`@`计算余弦相似度。
```python
import torch
from visual_bge.visual_bge.modeling import Visualized_BGE

# 加载多模态模型
model = Visualized_BGE(model_name_bge="BAAI/bge-base-en-v1.5",
                        model_weight="../../models/bge/Visualized_base_en_v1.5.pth")
model.eval()

# 关闭梯度计算，加速向量推理
with torch.no_grad():
    text_emb = model.encode(text="datawhale开源组织的logo")
    img_emb_1 = model.encode(image="../../data/C3/imgs/datawhale01.png")
    multi_emb_1 = model.encode(image="../../data/C3/imgs/datawhale01.png", text="datawhale开源组织的logo")
    img_emb_2 = model.encode(image="../../data/C3/imgs/datawhale02.png")
    multi_emb_2 = model.encode(image="../../data/C3/imgs/datawhale02.png", text="datawhale开源组织的logo")

# 计算向量之间余弦相似度
sim_1 = img_emb_1 @ img_emb_2.T
sim_2 = img_emb_1 @ multi_emb_1.T
sim_3 = text_emb @ multi_emb_1.T
sim_4 = multi_emb_1 @ multi_emb_2.T

print("=== 相似度计算结果 ===")
print(f"纯图像 vs 纯图像: {sim_1}")
print(f"图文结合1 vs 纯图像: {sim_2}")
print(f"图文结合1 vs 纯文本: {sim_3}")
print(f"图文结合1 vs 图文结合2: {sim_4}")

# 打印向量维度与向量样例
print("\n=== 嵌入向量信息 ===")
print(f"多模态向量维度: {multi_emb_1.shape}")
print(f"图像向量维度: {img_emb_1.shape}")
print(f"多模态向量示例 (前10个元素): {multi_emb_1[0][:10]}")
print(f"图像向量示例 (前10个元素):   {img_emb_1[0][:10]}")
```

> 知识点：点积结果越接近 `1`，代表两个内容语义越相似。

## 二、LangChain + FAISS 向量数据库（创建‑保存‑加载‑检索）
FAISS是Facebook开源的高性能向量检索库；通过LangChain封装，将文本转为向量存入本地索引，后续可加载索引做检索。
```python
from langchain_community.vectorstores import FAISS
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_core.documents import Document

# 1.准备文档与中文嵌入模型
texts = [
    "张三是法外狂徒",
    "FAISS是一个用于高效相似性搜索和密集向量聚类的库。",
    "LangChain是一个用于开发由语言模型驱动的应用程序的框架。"
]
docs = [Document(page_content=t) for t in texts]
embeddings = HuggingFaceEmbeddings(model_name="BAAI/bge-small-zh-v1.5")

# 2.构建向量库，保存索引至本地磁盘
vectorstore = FAISS.from_documents(docs, embeddings)
local_faiss_path = "./faiss_index_store"
vectorstore.save_local(local_faiss_path)
print(f"FAISS index has been saved to {local_faiss_path}")

# 3.加载本地索引，执行相似度检索
loaded_vectorstore = FAISS.load_local(
    local_faiss_path,
    embeddings,
    allow_dangerous_deserialization=True
)

query = "FAISS是做什么的？"
results = loaded_vectorstore.similarity_search(query, k=1)

print(f"\n查询: '{query}'")
print("相似度最高的文档:")
for doc in results:
    print(f"- {doc.page_content}")
```

## 三、LlamaIndex 向量索引（方案一：创建并持久化索引，不查询）
LlamaIndex使用`VectorStoreIndex`管理知识库索引；`Settings.embed_model`全局统一指定嵌入模型，`persist()`将索引保存到文件夹。
```python
from llama_index.core import VectorStoreIndex, Document, Settings
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

# 1.全局配置嵌入模型
Settings.embed_model = HuggingFaceEmbedding("BAAI/bge-small-zh-v1.5")

# 2.准备文档数据
texts = [
    "张三是法外狂徒",
    "LlamaIndex是一个用于构建和查询私有或领域特定数据的框架。",
    "它提供了数据连接、索引和查询接口等工具。"
]
docs = [Document(text=t) for t in texts]

# 3.生成索引并持久化存储
index = VectorStoreIndex.from_documents(docs)
persist_path = "./llamaindex_index_store"
index.storage_context.persist(persist_dir=persist_path)
print(f"LlamaIndex 索引已保存至: {persist_path}")
```

## 四、LlamaIndex 向量索引（方案二：创建‑保存‑加载‑检索完整流程）
完整闭环示例：构建索引保存到本地，再通过`StorageContext`加载回来，使用Retriever检索相似内容。
```python
from llama_index.core import VectorStoreIndex, Document, Settings
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

# 1.准备文档、配置嵌入模型
texts = [
    "张三是法外狂徒",
    "FAISS是一个用于高效相似性搜索和密集向量聚类的库。",
    "LangChain是一个用于开发由语言模型驱动的应用程序的框架。"
]
docs = [Document(text=t) for t in texts]
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-zh-v1.5")

# 2.创建索引并保存
index = VectorStoreIndex.from_documents(docs)
persist_path = "./llamaindex_index_store"
index.storage_context.persist(persist_dir=persist_path)
print(f"LlamaIndex index has been saved to {persist_path}")

# 3.从磁盘加载索引，执行相似度搜索
from llama_index.core import load_index_from_storage, StorageContext

storage_context = StorageContext.from_defaults(persist_dir=persist_path)
loaded_index = load_index_from_storage(storage_context)

retriever = loaded_index.as_retriever(similarity_top_k=1)
query = "FAISS是做什么的？"
results = retriever.retrieve(query)

print(f"\n查询: '{query}'")
print("相似度最高的文档:")
for node in results:
    print(f"- {node.node.text}")
```

---
## 完整合并源码（一次性运行）
```python
import torch
from visual_bge.visual_bge.modeling import Visualized_BGE

model = Visualized_BGE(model_name_bge="BAAI/bge-base-en-v1.5",
                        model_weight="../../models/bge/Visualized_base_en_v1.5.pth")
model.eval()
with torch.no_grad():
    text_emb = model.encode(text="datawhale开源组织的logo")
    img_emb_1 = model.encode(image="../../data/C3/imgs/datawhale01.png")
    multi_emb_1 = model.encode(image="../../data/C3/imgs/datawhale01.png", text="datawhale开源组织的logo")
    img_emb_2 = model.encode(image="../../data/C3/imgs/datawhale02.png")
    multi_emb_2 = model.encode(image="../../data/C3/imgs/datawhale02.png", text="datawhale开源组织的logo")
# 计算相似度
sim_1 = img_emb_1 @ img_emb_2.T
sim_2 = img_emb_1 @ multi_emb_1.T
sim_3 = text_emb @ multi_emb_1.T
sim_4 = multi_emb_1 @ multi_emb_2.T
print("=== 相似度计算结果 ===")
print(f"纯图像 vs 纯图像: {sim_1}")
print(f"图文结合1 vs 纯图像: {sim_2}")
print(f"图文结合1 vs 纯文本: {sim_3}")
print(f"图文结合1 vs 图文结合2: {sim_4}")
# 向量信息分析
print("\n=== 嵌入向量信息 ===")
print(f"多模态向量维度: {multi_emb_1.shape}")
print(f"图像向量维度: {img_emb_1.shape}")
print(f"多模态向量示例 (前10个元素): {multi_emb_1[0][:10]}")
print(f"图像向量示例 (前10个元素):   {img_emb_1[0][:10]}")


from langchain_community.vectorstores import FAISS
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_core.documents import Document
# 1. 示例文本和嵌入模型
texts = [
    "张三是法外狂徒",
    "FAISS是一个用于高效相似性搜索和密集向量聚类的库。",
    "LangChain是一个用于开发由语言模型驱动的应用程序的框架。"
]
docs = [Document(page_content=t) for t in texts]
embeddings = HuggingFaceEmbeddings(model_name="BAAI/bge-small-zh-v1.5")
# 2. 创建向量存储并保存到本地
vectorstore = FAISS.from_documents(docs, embeddings)
local_faiss_path = "./faiss_index_store"
vectorstore.save_local(local_faiss_path)
print(f"FAISS index has been saved to {local_faiss_path}")
# 3. 加载索引并执行查询
# 加载时需指定相同的嵌入模型，并允许反序列化
loaded_vectorstore = FAISS.load_local(
    local_faiss_path,
    embeddings,
    allow_dangerous_deserialization=True
)
# 执行相似性搜索
query = "FAISS是做什么的？"
results = loaded_vectorstore.similarity_search(query, k=1)
print(f"\n查询: '{query}'")
print("相似度最高的文档:")
for doc in results:
    print(f"- {doc.page_content}")


from llama_index.core import VectorStoreIndex, Document, Settings
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
# 1. 配置全局嵌入模型
Settings.embed_model = HuggingFaceEmbedding("BAAI/bge-small-zh-v1.5")
# 2. 创建示例文档
texts = [
    "张三是法外狂徒",
    "LlamaIndex是一个用于构建和查询私有或领域特定数据的框架。",
    "它提供了数据连接、索引和查询接口等工具。"
]
docs = [Document(text=t) for t in texts]
# 3. 创建索引并持久化到本地
index = VectorStoreIndex.from_documents(docs)
persist_path = "./llamaindex_index_store"
index.storage_context.persist(persist_dir=persist_path)
print(f"LlamaIndex 索引已保存至: {persist_path}")


from llama_index.core import VectorStoreIndex, Document, Settings
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
# 1. 示例文本和嵌入模型（和FAISS代码文本完全一致）
texts = [
    "张三是法外狂徒",
    "FAISS是一个用于高效相似性搜索和密集向量聚类的库。",
    "LangChain是一个用于开发由语言模型驱动的应用程序的框架。"
]
docs = [Document(text=t) for t in texts]
# 全局配置嵌入模型（等价于FAISS里的embeddings对象）
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-zh-v1.5")
# 2. 创建向量索引并持久化保存到本地
index = VectorStoreIndex.from_documents(docs)
persist_path = "./llamaindex_index_store"
index.storage_context.persist(persist_dir=persist_path)
print(f"LlamaIndex index has been saved to {persist_path}")
# 3. 加载索引并执行查询
from llama_index.core import load_index_from_storage, StorageContext
# 加载本地索引
storage_context = StorageContext.from_defaults(persist_dir=persist_path)
loaded_index = load_index_from_storage(storage_context)
# 获取检索器，k=1，取相似度最高1条结果
retriever = loaded_index.as_retriever(similarity_top_k=1)
# 执行相似度搜索
query = "FAISS是做什么的？"
results = retriever.retrieve(query)
print(f"\n查询: '{query}'")
print("相似度最高的文档:")
for node in results:
    print(f"- {node.node.text}")
```

## 方案对比小结
|方案|特点|适用场景|
|---|---|---|
|Visual‑BGE|文本、图片、图文多模态向量|图文检索，跨模态知识库|
|LangChain‑FAISS|底层向量库，轻量，速度快|LangChain生态，本地小型知识库|
|LlamaIndex VectorStoreIndex|开箱即用索引，自带存储上下文|LlamaIndex生态，RAG问答系统|


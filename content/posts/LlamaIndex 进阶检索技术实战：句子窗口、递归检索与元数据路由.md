---
title: LlamaIndex 进阶检索技术实战：句子窗口、递归检索与元数据路由
published: 2026-08-31
description: 'LlamaIndex 进阶检索技术实战：句子窗口、递归检索与元数据路由'
image: '/assets/desktop-banner/23.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# LlamaIndex 进阶检索技术实战：句子窗口、递归检索与元数据路由
## 📌实验概述
本实验基于 LlamaIndex 框架，针对「普通切片丢上下文」「Excel 多表问答」两类痛点，依次实现并对比三种进阶检索方案：

1. **方案一 · 句子窗口检索（Sentence‑Window）**：解决 PDF 长文档切片后上下文丢失、易产生幻觉的问题；
2. **方案二 · 递归检索 RecursiveRetriever + PandasQueryEngine**：Excel 多工作表，先向量路由到对应表，再让 LLM 生成 pandas 代码精确运算；
3. **方案三 · 两步路由 + 元数据过滤**：纯向量实现，先摘要索引路由到工作表，再用元数据过滤精准检索表格内容。

三者共用 DeepSeek 大模型与 BGE 中文嵌入模型，前两个方案面向 PDF，后两个面向 Excel 电影数据表。

> 环境依赖：`python-dotenv` 读取 `.env` 密钥、`DeepSeek` LLM 接口、`HuggingFaceEmbedding` 嵌入模型、`nltk` 分句数据包。

---

## 方案一：SentenceWindowNodeParser 句子窗口检索（PDF 长文档增强）

### 1.1 原理说明
普通分块会把长文档切成独立片段。一个句子被切出后，其**前后几句上下文信息丢失**，大模型回答时缺少背景，容易产生幻觉。

`SentenceWindowNodeParser` 解决思路：
1. 把文档按句切分，每句生成一个节点（Node）；
2. 取出目标句子时，同时将其前后 `window_size` 个句子打包存入 `window` 元数据；
3. 检索时向量命中**短句**（快、准）；
4. 后处理器 `MetadataReplacementPostProcessor` 把命中的短句替换成**完整窗口上下文**，再送入 LLM 生成答案。
> 核心思想：**向量检索用短句，答案生成用长上下文。**

### 1.2 依赖导入与环境配置
导入 nltk 分句工具并下载数据包；导入句子窗口解析器、索引、DeepSeek 大模型、BGE 嵌入模型与元数据替换后处理器；通过 `Settings` 全局配置大模型与嵌入模型。
```python
import os
# 放行nltk代理下载限制
os.environ["NLTK_ALLOW_PROXIED_URLOPEN"] = "1"
import nltk
# 下载需要的数据包
nltk.download("punkt")
nltk.download("stopwords")
from llama_index.core.node_parser import SentenceWindowNodeParser, SentenceSplitter
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.llms.deepseek import DeepSeek
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.core.postprocessor import MetadataReplacementPostProcessor

# 1. 配置全局模型
Settings.llm = DeepSeek(model="deepseek-v4-flash", temperature=0.1, api_key=os.getenv("DEEPSEEK_API_KEY"))
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en")
```

### 1.3 加载 PDF 文档
使用 `SimpleDirectoryReader` 配合 `input_files` 参数读取单篇 PDF，返回 LlamaIndex 标准 Document 对象列表。
```python
# 2. 加载PDF文档
documents = SimpleDirectoryReader(
    input_files=["../../data/C3/pdf/IPCC_AR6_WGII_Chapter03.pdf"]
).load_data()
```

### 1.4 创建节点并构建双索引
构建两套索引用于对比：
- **句子窗口索引**：`SentenceWindowNodeParser` 生成，`window_size=3` 表示当前句前后各取 3 句作为上下文窗口；
- **基准索引**：普通 `SentenceSplitter(chunk_size=512)` 固定长度分块，作为对照实验组。
```python
# 3. 创建节点 & 构建索引
# 3.1 句子‑窗口检索节点解析器
node_parser = SentenceWindowNodeParser.from_defaults(
    window_size=3,                     # 当前句子前后各取3句上下文
    window_metadata_key="window",      # 存储完整窗口上下文的元数据键名
    original_text_metadata_key="original_text", # 保存原始短句
)
sentence_nodes = node_parser.get_nodes_from_documents(documents)
sentence_index = VectorStoreIndex(sentence_nodes)

# 3.2 普通固定长度分块索引（对照组，基准实验）
base_parser = SentenceSplitter(chunk_size=512)
base_nodes = base_parser.get_nodes_from_documents(documents)
base_index = VectorStoreIndex(base_nodes)
```

### 1.5 构建两个查询引擎
- 句子窗口引擎：`similarity_top_k=2` 召回 2 个节点，并通过 `MetadataReplacementPostProcessor(target_metadata_key="window")` 把检索内容替换为窗口上下文；
- 基准引擎：普通检索，无后处理。
```python
# 4. 构建查询引擎
sentence_query_engine = sentence_index.as_query_engine(
    similarity_top_k=2,
    node_postprocessors=[
        MetadataReplacementPostProcessor(target_metadata_key="window")
        # 后处理器：把检索到节点的内容替换为window窗口上下文
    ],
)
base_query_engine = base_index.as_query_engine(similarity_top_k=2)
```

### 1.6 执行查询并对比结果
对同一个问题分别用两套引擎查询，打印回答进行对比，观察句子窗口检索是否提供更完整的上下文信息。
```python
# 5. 查询对比
query = "What are the concerns surrounding the AMOC?"
print(f"查询: {query}\n")
print("--- 句子窗口检索结果 ---")
window_response = sentence_query_engine.query(query)
print(f"回答: {window_response}\n")
print("--- 常规检索结果 ---")
base_response = base_query_engine.query(query)
print(f"回答: {base_response}\n")
```

---

## 方案二：RecursiveRetriever 递归检索 + PandasQueryEngine（Excel 多表问答）

### 2.1 原理说明
适合 Excel 含多张工作表、每张对应不同年份数据的场景：
1. 读取每个工作表，生成**简短文本摘要**；
2. 所有摘要构成顶层向量索引；
3. 用户提问 → 向量检索匹配对应工作表的摘要；
4. `RecursiveRetriever` 自动路由，调用该表对应的 `PandasQueryEngine`；
5. `PandasQueryEngine` 让 LLM 生成可执行 pandas 代码，在原始数据表上运算得到精确结果。

> 优点：数值计算、排序、求最值、统计类问题结果精准。
> 缺点：存在 LLM 写出错误 pandas 代码的风险。

### 2.2 依赖导入与模型配置
导入 pandas、IndexNode 摘要节点、PandasQueryEngine、RecursiveRetriever、RetrieverQueryEngine 等组件，配置 DeepSeek 与 BGE 中文模型。
```python
import os
import pandas as pd
from dotenv import load_dotenv
from llama_index.core import VectorStoreIndex
from llama_index.core.schema import IndexNode
from llama_index.experimental.query_engine import PandasQueryEngine
from llama_index.core.retrievers import RecursiveRetriever
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.llms.deepseek import DeepSeek
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.core import Settings

load_dotenv()
# 配置全局模型
Settings.llm = DeepSeek(model="deepseek-chat", api_key=os.getenv("DEEPSEEK_API_KEY"))
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-zh-v1.5")
```

### 2.3 加载 Excel，为每个工作表创建查询引擎与摘要节点
遍历所有工作表，对每张表：
1. 创建 `PandasQueryEngine` 用于表内运算；
2. 创建摘要节点 `IndexNode`（绑定 `index_id=sheet_name`）用于顶层路由；
3. 将「表名 → 查询引擎」存入字典，供 RecursiveRetriever 跳转使用。
```python
# 1.加载Excel，为每个工作表创建查询引擎和摘要节点
excel_file = '../../data/C3/excel/movie.xlsx'
xls = pd.ExcelFile(excel_file)
df_query_engines = {}
all_nodes = []

for sheet_name in xls.sheet_names:
    df = pd.read_excel(xls, sheet_name=sheet_name)
    
    # 为当前工作表创建 Pandas 查询引擎（可生成pandas代码查询表格）
    query_engine = PandasQueryEngine(df=df, llm=Settings.llm, verbose=True)
    
    # 创建摘要节点IndexNode，保存工作表简短描述，用于顶层向量检索
    year = sheet_name.replace('年份_', '')
    summary = f"这个表格包含了年份为 {year} 的电影信息，可以用来回答关于这一年电影的具体问题。"
    node = IndexNode(text=summary, index_id=sheet_name)
    all_nodes.append(node)
    
    # 工作表名 → 查询引擎映射字典保存
    df_query_engines[sheet_name] = query_engine
```

### 2.4 构建顶层索引与递归检索器
- 顶层 `VectorStoreIndex(all_nodes)` 只存放各工作表摘要；
- `as_retriever(similarity_top_k=1)` 生成顶层检索器；
- `RecursiveRetriever` 把「检索器 dict + 查询引擎 dict」组装成可多层跳转的递归检索器；
- 外层用 `RetrieverQueryEngine` 封装成完整查询引擎。
```python
# 2.顶层向量索引：只存放各个表格摘要
vector_index = VectorStoreIndex(all_nodes)

# 3.递归检索器搭建
vector_retriever = vector_index.as_retriever(similarity_top_k=1)

recursive_retriever = RecursiveRetriever(
    "vector",
    retriever_dict={"vector": vector_retriever},
    query_engine_dict=df_query_engines,
    verbose=True,
)

# 4.外层查询引擎
query_engine = RetrieverQueryEngine.from_args(recursive_retriever)
```

### 2.5 执行查询
向引擎提问，递归检索器先路由到对应年份工作表，再由 PandasQueryEngine 运算返回精确结果。
```python
# 5.执行查询
query = "1994年评分人数最少的电影是哪一部？"
print(f"查询: {query}")
response = query_engine.query(query)
print(f"回答: {response}")
```

---

## 方案三：两步路由 + 元数据过滤检索（纯向量版 Excel 问答）

### 3.1 原理说明
不使用 pandas 代码执行器，全部走向量检索：
1. 每个工作表生成两份文档：**摘要文档**（用于路由）+ **完整表格文本文档**（用于问答）；
2. 两份文档都打上相同的 `sheet_name` 元数据标签；
3. **第一步（路由）**：在摘要索引中向量检索，判断问题对应哪张工作表；
4. **第二步（检索）**：用 `ExactMatchFilter` 元数据过滤，在内容索引中**只检索命中工作表**的内容；
5. 将筛选后的表格文本送入 LLM 生成答案。

> 与方案二对比：方案二 = 向量路由 + pandas 代码运算；方案三 = 向量路由 + 向量检索表格内容。方案三无法完成复杂数值计算，但无代码执行风险。

### 3.2 依赖导入与模型配置
导入 pandas、VectorStoreIndex、VectorIndexRetriever、RetrieverQueryEngine、MetadataFilters、ExactMatchFilter 等，配置全局模型。
```python
import os
import pandas as pd
from dotenv import load_dotenv
from llama_index.core import VectorStoreIndex, Document, Settings
from llama_index.core.retrievers import VectorIndexRetriever
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core.vector_stores import MetadataFilters, ExactMatchFilter
from llama_index.llms.deepseek import DeepSeek
from llama_index.embeddings.huggingface import HuggingFaceEmbedding

load_dotenv()
# 全局模型配置
Settings.llm = DeepSeek(model="deepseek-chat", api_key=os.getenv("DEEPSEEK_API_KEY"))
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-zh-v1.5")
```

### 3.3 加载 Excel 并生成摘要文档与内容文档
遍历工作表：
1. 清洗「评分人数」字段（去掉"人评价"文字，转为纯数字，便于检索理解）；
2. 生成带 `sheet_name` 元数据的**摘要文档**；
3. 将 DataFrame 转成纯文本，生成带相同 `sheet_name` 元数据的**内容文档**。
```python
# 1.加载和预处理Excel
excel_file = '../../data/C3/excel/movie.xlsx'
xls = pd.ExcelFile(excel_file)
summary_docs = []
content_docs = []

print("开始加载和处理Excel文件...")
for sheet_name in xls.sheet_names:
    df = pd.read_excel(xls, sheet_name=sheet_name)
    
    # 清洗评分人数字段，去除文字转为纯数字
    if '评分人数' in df.columns:
        df['评分人数'] = df['评分人数'].astype(str).str.replace('人评价', '').str.strip()
        df['评分人数'] = pd.to_numeric(df['评分人数'], errors='coerce').fillna(0).astype(int)
    
    # 摘要文档（用于第一步路由检索）
    year = sheet_name.replace('年份_', '')
    summary_text = f"这个表格包含了年份为 {year} 的电影信息，包括电影名称、导演、评分、评分人数等。"
    summary_doc = Document(
        text=summary_text,
        metadata={"sheet_name": sheet_name}
    )
    summary_docs.append(summary_doc)
    
    # 完整表格内容文档（用于第二步问答检索）
    content_text = df.to_string(index=False)
    content_doc = Document(
        text=content_text,
        metadata={"sheet_name": sheet_name}
    )
    content_docs.append(content_doc)

print("数据加载和处理完成。\n")
```

### 3.4 构建双份独立向量索引
- `summary_index`：摘要索引，负责路由定位工作表；
- `content_index`：内容索引，负责检索具体表格内容。
```python
# 2.构建两份独立向量索引
summary_index = VectorStoreIndex(summary_docs)
content_index = VectorStoreIndex(content_docs)
print("摘要索引和内容索引构建完成。\n")
```

### 3.5 封装两步式查询函数
`query_safe_recursive` 封装完整两步逻辑：
- **第一步**：在摘要索引检索 `similarity_top_k=1`，取出命中节点的 `sheet_name` 元数据；
- **第二步**：在内容索引上构造带 `ExactMatchFilter(key="sheet_name", value=matched_sheet_name)` 的检索器，只检索目标工作表，再组装查询引擎生成答案。
```python
# 3.两步查询封装函数
def query_safe_recursive(query_str):
    print(f"--- 开始执行查询 ---")
    print(f"查询: {query_str}")
    
    # 第一步：路由，找对应的工作表
    print("\n第一步：在摘要索引中进行路由...")
    summary_retriever = VectorIndexRetriever(index=summary_index, similarity_top_k=1)
    retrieved_nodes = summary_retriever.retrieve(query_str)
    
    if not retrieved_nodes:
        return "抱歉，未能找到相关的电影年份信息。"
    
    matched_sheet_name = retrieved_nodes[0].node.metadata['sheet_name']
    print(f"路由结果：匹配到工作表 -> {matched_sheet_name}")
    
    # 第二步：带元数据过滤，检索对应工作表完整内容
    print("\n第二步：在内容索引中检索具体信息...")
    content_retriever = VectorIndexRetriever(
        index=content_index,
        similarity_top_k=1,
        filters=MetadataFilters(
            filters=[ExactMatchFilter(key="sheet_name", value=matched_sheet_name)]
        )
    )
    
    query_engine = RetrieverQueryEngine.from_args(content_retriever)
    response = query_engine.query(query_str)
    
    print("--- 查询执行结束 ---\n")
    return response
```

### 3.6 执行查询
调用封装函数，完成「路由 → 过滤检索 → 生成」三步，输出最终回答。
```python
# 4.执行查询
query = "1994年评分人数最少的电影是哪一部？"
response = query_safe_recursive(query)
print(f"最终回答: {response}")
```

---

## 三种技术横向对比

| 对比维度 | 方案一 句子‑窗口检索 | 方案二 递归检索+Pandas | 方案三 两步路由+元数据过滤 |
|---|---|---|---|
| **技术路线** | 向量检索 + 上下文窗口后处理 | 双层递归路由 + LLM生成Pandas代码 | 双层向量索引 + metadata精确过滤 |
| **适用文档** | PDF长文本、报告、论文 | Excel多表，统计/排序/最值问题 | Excel表格，偏信息检索问答 |
| **核心优势** | 召回上下文完整，缓解切片丢信息、减少幻觉 | 数值计算、聚合统计结果精准 | 纯向量，无代码执行风险，逻辑清晰 |
| **主要劣势** | 不能做数值运算，检索开销略升 | 有概率生成错误pandas代码 | 复杂统计计算能力弱 |
| **是否执行代码** | 否 | 是（pandas） | 否 |
| **上下文处理** | 窗口元数据自动补全 | 摘要→引擎路由 | 摘要路由→内容过滤 |
| **推荐场景** | 长文知识库问答 | 财务/统计类表格问答 | 表格信息类问答、安全要求高场景 |

## 实验结论与选型建议
1. **长文档（PDF/论文）优先用方案一**：用短句检索保证精度，用窗口上下文保证答案完整性，是三类中缓解幻觉最有效的方案；
2. **数值型 Excel 统计问题用方案二**：求最值、排序、聚合等必须让 LLM 生成 pandas 代码，否则纯文本检索无法准确运算；
3. **信息型表格问答、或对代码执行安全性敏感时用方案三**：用元数据过滤替代代码执行，路由清晰、无越权风险，但别指望它做复杂计算；
4. 若同时需要"多表 + 数值精确"，可考虑**方案二做路由、方案三做安全兜底**的组合思路。

---

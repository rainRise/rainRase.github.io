---
title: Visual‑BGE + Milvus 多模态图文图像检索
published: 2026-08-31
description: 'Visual‑BGE + Milvus 多模态图文图像检索'
image: '/assets/desktop-banner/22.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# Visual‑BGE + Milvus 多模态图文图像检索实战
## 📌项目简介
本项目搭建一套完整**图文混合跨模态图像检索系统**：使用 Visual‑BGE 多模态模型将图片、图文组合文本编码为稠密向量；Milvus向量数据库存储图像向量并建立HNSW索引；输入查询图+查询文字进行检索；最后使用OpenCV、PIL绘制画布可视化返回的检索结果。整体流程：环境参数初始化→编码器封装→Milvus集合创建→图像批量入库→向量索引构建→加载集合→图文检索→结果可视化→资源释放清理。

## 1.全局常量初始化设置
提前定义模型名称、模型权重路径、图像数据集目录、Milvus集合名称、Milvus服务地址，后续所有代码统一读取此处配置，便于项目修改维护。
```python
import os
from tqdm import tqdm
from glob import glob
import torch
from visual_bge.visual_bge.modeling import Visualized_BGE
from pymilvus import MilvusClient, FieldSchema, CollectionSchema, DataType
import numpy as np
import cv2
from PIL import Image

# 1. 初始化设置
MODEL_NAME = "BAAI/bge-base-en-v1.5"
MODEL_PATH = "../../models/bge/Visualized_base_en_v1.5.pth"
DATA_DIR = "../../data/C3"
COLLECTION_NAME = "multimodal_demo"
MILVUS_URI = "http://localhost:19530"
```

## 2.封装Encoder编码器类
`Encoder`类负责加载Visual‑BGE模型，提供两种编码方法：
1. `encode_query(image_path, text)`：图文混合编码，用于检索查询；
2. `encode_image(image_path)`：仅输入图片，生成纯图像向量，用于数据库入库。

`self.model.eval()`关闭模型训练模式；`with torch.no_grad()`禁用梯度计算，加速推理，节省显存；`tolist()`将torch张量转为Python列表；`[0]`去掉向量外层多余的batch维度。
```python
# 2. 定义工具 (编码器和可视化函数)
class Encoder:
    """编码器类，用于将图像和文本编码为向量。"""
    def __init__(self, model_name: str, model_path: str):
        self.model = Visualized_BGE(model_name_bge=model_name, model_weight=model_path)
        self.model.eval()

    def encode_query(self, image_path: str, text: str) -> list[float]:
        with torch.no_grad():
            query_emb = self.model.encode(image=image_path, text=text)
        return query_emb.tolist()[0]
        #`.tolist()`：把 AI 专用张量，变成 Python 能看懂的列表
        # `[0]`：剥掉最外面那一层方框

    def encode_image(self, image_path: str) -> list[float]:
        with torch.no_grad():
            query_emb = self.model.encode(image=image_path)
        return query_emb.tolist()[0]
```

## 3.可视化画布函数 visualize_results
该函数用来生成一张全景拼接效果图：左侧放置带红色边框的**查询原图（Query）**，右侧网格排布检索返回的Top‑N图像，每张图附带黑色边框+索引号标记。
- `np.full()`：创建空白白色画布 `panoramic_image`，画布大小 = 单张图片尺寸 × 行列数；
- `np.hstack()`：横向拼接【查询图区域】+【检索结果网格画布】得到最终全景图；
- `cv2.copyMakeBorder()`：给图片添加边框；
- `cv2.putText()`：添加文字标签；
- `cv2.resize()`：统一缩放所有图片到固定尺寸。
```python
# 创建空白画布
def visualize_results(query_image_path: str, retrieved_images: list, img_height: int = 300, img_width: int = 300, row_count: int = 3) -> np.ndarray:
    # 存**多维数据**的容器，在图像项目里你可以直接理解成：**图片的数据格式**
    """从检索到的图像列表创建一个全景图用于可视化。"""
    panoramic_width = img_width * row_count
    panoramic_height = img_height * row_count
    panoramic_image = np.full((panoramic_height, panoramic_width, 3), 255, dtype=np.uint8)
    # `np.full()`：创建一个**全是同一个数字**的数组
    # np.full(shape, fill_value, dtype)
    # `shape`：数组形状 `(高, 宽, 通道数)`
    query_display_area = np.full((panoramic_height, img_width, 3), 255, dtype=np.uint8)
    # 处理查询图像
    query_pil = Image.open(query_image_path).convert("RGB")
    query_cv = np.array(query_pil)[:, :, ::-1]
    # 图像数据载体必须是 np.ndarray
    resized_query = cv2.resize(query_cv, (img_width, img_height))
    bordered_query = cv2.copyMakeBorder(resized_query, 10, 10, 10, 10, cv2.BORDER_CONSTANT, value=(255, 0, 0))
    query_display_area[img_height * (row_count - 1):, :] = cv2.resize(bordered_query, (img_width, img_height))
    cv2.putText(query_display_area, "Query", (10, panoramic_height - 20), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 0, 0), 2)
    # 处理检索到的图像
    for i, img_path in enumerate(retrieved_images):
        row, col = i // row_count, i % row_count
        start_row, start_col = row * img_height, col * img_width
        
        retrieved_pil = Image.open(img_path).convert("RGB")
        retrieved_cv = np.array(retrieved_pil)[:, :, ::-1]
        resized_retrieved = cv2.resize(retrieved_cv, (img_width - 4, img_height - 4))
        bordered_retrieved = cv2.copyMakeBorder(resized_retrieved, 2, 2, 2, 2, cv2.BORDER_CONSTANT, value=(0, 0, 0))
        panoramic_image[start_row:start_row + img_height, start_col:start_col + img_width] = bordered_retrieved
        
        # 添加索引号
        cv2.putText(panoramic_image, str(i), (start_col + 10, start_row + 30), cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 0, 255), 2)
    return np.hstack([query_display_area, panoramic_image])
```

## 4.初始化编码器与Milvus客户端、创建Collection集合
1. 实例化编码器对象；建立Milvus客户端连接本地Milvus服务；
2. 如果集合名称已经存在，`drop_collection()`删除旧集合，防止字段冲突；
3. `glob()`遍历文件夹，获取所有待入库PNG图像路径；
4. 使用第一张图片编码，自动读取向量维度`dim`，不需要手动填写向量维度；
5. `FieldSchema`定义三张字段：自增主键id、浮点向量vector、存储原图路径的字符串字段image_path；
6. `CollectionSchema`封装字段结构，`create_collection()`在Milvus数据库正式创建集合。
```python
# 3. 初始化客户端
print("--> 正在初始化编码器和Milvus客户端...")
encoder = Encoder(MODEL_NAME, MODEL_PATH)
milvus_client = MilvusClient(uri=MILVUS_URI)

# 4. 创建 Milvus Collection
print(f"\n--> 正在创建 Collection '{COLLECTION_NAME}'")
if milvus_client.has_collection(COLLECTION_NAME):
    milvus_client.drop_collection(COLLECTION_NAME)
    print(f"已删除已存在的 Collection: '{COLLECTION_NAME}'")

image_list = glob(os.path.join(DATA_DIR, "dragon", "*.png"))
if not image_list:
    raise FileNotFoundError(f"在 {DATA_DIR}/dragon/ 中未找到任何 .png 图像。")

dim = len(encoder.encode_image(image_list[0]))
fields = [
    # 主键字段，设置自增 (auto_id=True)
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    # 向量字段，维度与模型的输出向量维度一致
    FieldSchema(name="vector", dtype=DataType.FLOAT_VECTOR, dim=dim),
    # 存储原图像路径的标量字段，最大长度限制 512 字符
    FieldSchema(name="image_path", dtype=DataType.VARCHAR, max_length=512),
]
# 创建集合 Schema
schema = CollectionSchema(fields, description="多模态图文检索")
print("Schema 结构:")
print(schema)
# 创建集合
milvus_client.create_collection(collection_name=COLLECTION_NAME, schema=schema)
print(f"成功创建 Collection: '{COLLECTION_NAME}'")
print("Collection 结构:")
print(milvus_client.describe_collection(collection_name=COLLECTION_NAME))
```

## 5.批量生成向量，向Milvus插入图像数据
遍历全部图片路径，调用`encode_image()`生成图像向量，每条数据打包成字典`{"vector":向量, "image_path":图片路径}`存入列表；最后一次性批量插入Milvus；`tqdm`生成进度条，实时查看入库进度。
```python
# 5. 准备并插入数据
print(f"\n--> 正在向 '{COLLECTION_NAME}' 插入数据")
data_to_insert = []
for image_path in tqdm(image_list, desc="生成图像嵌入"):    # `tqdm`：进度条，屏幕上会显示「生成图像嵌入」+ 进度百分比
    vector = encoder.encode_image(image_path)
    data_to_insert.append({"vector": vector, "image_path": image_path})

if data_to_insert:
    result = milvus_client.insert(collection_name=COLLECTION_NAME, data=data_to_insert)
    print(f"成功插入 {result['insert_count']} 条数据。")
```

## 6.为向量字段创建HNSW索引，加载集合进内存
### 索引四个参数详解
- `field_name="vector"`：要建立索引的字段名称，也就是我们存储稠密向量的字段；
- `index_type="HNSW"`：图索引，Hierarchical Navigable Small‑World，分层导航小世界。高速近似最近邻检索算法，检索速度快，适合百万级向量；
- `metric_type="COSINE"`：**余弦相似度**，衡量两个向量语义相似度。值越接近1代表语义越相似，图文检索场景首选；
- `params={"M": 16, "efConstruction": 256}`
    - `M`：图索引每个节点最多连接16条边；M越大召回率越高，内存占用上升；
    - `efConstruction`：建索引阶段候选邻居数量，数值越大索引质量越好、构建越慢。

`milvus_client.load_collection()`：把磁盘上的集合加载到内存，**只有加载后才能够执行向量检索**。
```python
# 6. 创建索引
print(f"\n--> 正在为 '{COLLECTION_NAME}' 创建索引")
index_params = milvus_client.prepare_index_params()
index_params.add_index(
    field_name="vector",
    index_type="HNSW",
    metric_type="COSINE",
    params={"M": 16, "efConstruction": 256}
)
milvus_client.create_index(collection_name=COLLECTION_NAME, index_params=index_params)
print("成功为向量字段创建 HNSW 索引。")
print("索引详情:")
print(milvus_client.describe_index(collection_name=COLLECTION_NAME, index_name="vector"))

milvus_client.load_collection(collection_name=COLLECTION_NAME)
print("已加载 Collection 到内存中。")
```

## 7.图文混合多模态向量检索
加载查询图片 + 查询文字，调用`encode_query()`生成图文融合查询向量；`milvus_client.search()`执行向量检索：
- `data=[query_vector]`：查询向量外层套列表，适配批量查询接口；
- `output_fields=["image_path"]`：检索结果额外返回图片路径字段；
- `limit=5`：返回相似度最高前5条结果；
- `search_params={"ef":128}`：检索时搜索邻居数量，ef越大召回效果越好；
- `[0]`取出外层batch维度，拿到检索结果列表；
- `enumerate`遍历命中结果，打印ID、相似度距离、图片路径，将图片路径存入`retrieved_images`列表，供可视化函数使用。
```python
# 7. 执行多模态检索
print(f"\n--> 正在 '{COLLECTION_NAME}' 中执行检索")
query_image_path = os.path.join(DATA_DIR, "dragon", "query.png")
query_text = "一条龙"
query_vector = encoder.encode_query(image_path=query_image_path, text=query_text)

search_results = milvus_client.search(
    collection_name=COLLECTION_NAME,
    data=[query_vector],
    output_fields=["image_path"],
    limit=5,
    search_params={"metric_type": "COSINE", "params": {"ef": 128}}
)[0]

retrieved_images = []
print("检索结果:")
for i, hit in enumerate(search_results):
    print(f"  Top {i+1}: ID={hit['id']}, 距离={hit['distance']:.4f}, 路径='{hit['entity']['image_path']}'")
    retrieved_images.append(hit['entity']['image_path'])
```

## 8.可视化结果、保存图片、资源释放清理
1. `panoramic_image = visualize_results(...)`：调用画布函数生成拼接完成的全景图片数组；
2. `combined_image_path`：使用`os.path.join()`拼接目录与文件名，定义结果图片保存的磁盘路径；
3. `cv2.imwrite(combined_image_path, panoramic_image)`：将内存中的图像数组写入磁盘，保存为png图片文件；
4. `Image.open(combined_image_path).show()`：调用系统图片查看器弹窗打开结果图；
5. `release_collection`：把集合从内存卸载，释放服务器内存资源，**磁盘数据还保留**；
6. `drop_collection`：彻底删除Milvus数据库内整个集合，向量数据全部清除。
> 开发实验环境一般检索完成直接drop；线上生产环境不要执行drop_collection。
```python
# 8. 可视化与清理
print(f"\n--> 正在可视化结果并清理资源")
if not retrieved_images:
    print("没有检索到任何图像。")
else:
    panoramic_image = visualize_results(query_image_path, retrieved_images)
    combined_image_path = os.path.join(DATA_DIR, "search_result.png")
    cv2.imwrite(combined_image_path, panoramic_image)
    print(f"结果图像已保存到: {combined_image_path}")
    Image.open(combined_image_path).show()

milvus_client.release_collection(collection_name=COLLECTION_NAME)
print(f"已从内存中释放 Collection: '{COLLECTION_NAME}'")
milvus_client.drop_collection(COLLECTION_NAME)
print(f"已删除 Collection: '{COLLECTION_NAME}'")
```

---
title: Unstructured PDF
published: 2026-08-30
description: 'Unstructured PDF'
image: '/assets/desktop-banner/20.jpeg'
tags: [自主学习]
category: '知识点'
draft: false 
lang: 'zh-CN'
---

# Unstructured PDF解析实战：hi_res与ocr_only策略对比
## 📌项目简介
Unstructured 是文档解析工具库，可以把 PDF 文件拆分成结构化元素（标题、段落、列表、图片等）。这里演示三种解析方式：通用partition解析、`hi_res`高精度解析模式、`ocr_only`光学文字识别模式，并且统计解析出来的文档元素类型。

## 1.通用方式加载解析PDF文档
使用`partition()`解析PDF文件，返回由各类文档元素组成的列表；借助`Counter`统计每一类元素的数量，查看PDF拆分结果。
```python
from unstructured.partition.auto import partition
from collections import Counter

# PDF文件路径
pdf_path = "../../data/C2/pdf/rag.pdf"

# 使用Unstructured加载并解析PDF文档
elements = partition(
    filename=pdf_path,
    content_type="application/pdf"
)
# 打印解析结果
print(f"解析完成: {len(elements)} 个元素, {sum(len(str(e)) for e in elements)} 字符")
# 统计元素类型
types = Counter(e.category for e in elements)
print(f"元素类型: {dict(types)}")
# 显示所有元素
print("\n所有元素:")
for i, element in enumerate(elements, 1):
    print(f"Element {i} ({element.category}):")
    print(element)
    print("=" * 60)
```

## 2.hi‑res高精度解析模式
`partition_pdf()`指定`strategy="hi_res"`，高精度解析策略。适合布局复杂、含有表格、图文混排的PDF文档，可以更好识别文档结构。
```python
from unstructured.partition.pdf import partition_pdf

pdf_path = "../../data/C2/pdf/rag.pdf"

print("======== hi_res 模式 ========")
elements_hi = partition_pdf(
    filename=pdf_path,
    strategy="hi_res"
)
for i, element in enumerate(elements_hi, 1) :
    print(f"Element {i} ({element.category})")
    print(element)
    print("=" * 60)
```

## 3.ocr_only光学识别模式
`strategy="ocr_only"`仅使用OCR光学字符识别，从PDF页面图像中提取文字，**适合扫描版、图片型PDF**。
```python
print("\n======== ocr_only 模式 ========")
element_ocr = partition_pdf(
    filename=pdf_path,
    strategy="ocr_only"
)
for i, element in enumerate(element_ocr, 1) :
    print(f"Element {i} ({element.category})")
    print(element)
    print("=" * 60)
```

---
## 模式对比小结
1. **hi_res**：布局感知解析，识别表格、标题、列表；速度较慢，适合原生PDF
2. **ocr_only**：纯图像文字识别，适合扫描件、图片PDF；无法识别原生PDF结构
3. partition自动模式：自动判断文档类型，选择默认策略解析

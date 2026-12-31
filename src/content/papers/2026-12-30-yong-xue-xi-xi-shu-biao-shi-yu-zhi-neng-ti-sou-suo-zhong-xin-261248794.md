---
title: Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse
  Representations
title_zh: 用学习稀疏表示与智能体搜索重新审视视觉文档检索
authors:
- Tz-Huan Hsu
- Jimmy Lin
affiliations:
- University of Waterloo
arxiv_id: '2612.48794'
url: https://arxiv.org/abs/2612.48794
pdf_url: https://arxiv.org/pdf/2612.48794
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agentic search · 学习稀疏检索
tags:
- Agentic Search
- Learned Sparse Retrieval
- Visual Document Retrieval
- V-SPLADE
- Inverted Index
- Multimodal
one_liner: 将Piika扩展至视觉文档，用V-SPLADE倒排索引驱动VLM智能体，在ViDoRe v2与OOD上反超一次性稠密基线
practical_value: '- 若业务涉及商品主图/详情页图片检索，可尝试用学习稀疏表示（如V-SPLADE类）编码图片并建Lucene倒排索引，配合VLM
  Agent做多轮检索与局部裁剪确认，避免维护高成本dense向量索引。

  - Agent工具设计值得参考：search返回小图预览，zoom按bbox裁剪原图局部细节；显式设定图像预算（100张）和时间预算，软终止触发时禁用工具并强制提交排名，适合生产环境成本控制。

  - 工程实现trick：将稀疏权重量化为 max(1, round(100w))，以伪文档方式写入Lucene term frequency，直接复用成熟倒排索引，避免额外自研检索组件。

  - 多语言/非英语场景下一次性稀疏检索与dense差距最大，Agent迭代收益也最大；电商出海多语言商品搜索可优先用低成本的稀疏索引+强Agent方案。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
视觉文档检索主流用 dense retriever 把 query 和 page image 映射到共享嵌入空间做语义匹配，效果好，但索引与检索成本高。学习稀疏检索支持倒排索引，效率高、存储省，但一次性检索效果与 dense 差距明显。受文本 agentic search 中强 Agent 能缩小 lexical 与 dense 差距的启发，论文追问：学习稀疏检索+倒排索引是否足以支撑视觉文档 agentic search？

## 方法关键点
- 扩展 Piika：将 BM25 替换为 V-SPLADE（0.25B ModernVBERT 骨干），用 Pyserini/Lucene 倒排索引检索图片稀疏向量。
- 索引时把非零权重量化为整数 impact：max(1, round(100w))，按伪文档方法存为 term frequency；查询时查表累加权重并同样量化，Lucene 评分等价于量化向量点积。
- 工具接口：search 返回 top-k（默认 k=3）图片预览和文本块；zoom 允许对指定 docid 和 bbox 裁剪原图局部区域，便于检查细节。
- 软终止策略同时限制时间（300s）和图像预算（100张），超限时禁用工具并提示提交排名。
- VLM backbone 采用 GPT-6.1-Terra 和 Qwen3.8-27B，仅用 V-SPLADE-Efficient 作为检索器。

## 关键实验
在 MMEB-V2 的 16 个视觉文档检索集上评估，含 ViDoRe v1 10 组、ViDoRe v2 4 组、OOD 2 组，对比 5 个 dense 和 2 个 V-SPLADE 一次性基线。结果：
- ViDoRe v1：一次性 V-SPLADE-Efficient nDCG@5 为 67.0，最强 dense 为 89.6；Piika+GPT-6.1-Terra 达 87.1，差距从 22.6 缩到 2.5。
- ViDoRe v2 与 OOD：GPT-6.1-Terra 平均 75.9 和 83.6，超过所有 dense 基线；OOD 的 ViDoSeek-page 达 95.6。
- 多语言提升最大：五个非英语查询集一次性 V-SPLADE 平均仅 28.4，Piika+GPT-6.1-Terra 拉到 78.8，+50.4。
- 行为对比：GPT-6.1-Terra 与 Qwen3.8-27B 的 previewed recall 相近（87.1% vs 88.2%），但 nDCG@5 高 9.8，工具调用 8.4 vs 11.7，token 不到一半。

## 最值得记住的一句话
学习稀疏检索+倒排索引配合强 VLM agentic loop，能在视觉文档搜索中弥补一次性检索与 dense 的差距，并在更难的分布外与多语言场景反超 dense 基线。

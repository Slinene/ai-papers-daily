---
title: 'TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models'
title_zh: TFM-Rank：基于表格基础模型的高效上下文学习排序
authors:
- Maojun Sun
- Yancheng Yuan
- Binyan Jiang
- Ruijian Han
- Jian Huang
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2612.46070'
url: https://arxiv.org/abs/2612.46070
pdf_url: https://arxiv.org/pdf/2612.46070
published: '2026-12-28'
collected: '2026-12-30'
category: RecSys
direction: 表格基础模型 · 上下文学习排序
tags:
- Tabular Foundation Models
- Learning to Rank
- In-Context Learning
- Query Clustering
- Context Compression
- NDCG
one_liner: 提出查询聚类与锚定压缩构建紧凑上下文，配合共享排序适配器实现高效上下文学习排序
practical_value: '- 可借鉴其「按候选特征相似度聚类的历史请求分组 + Anchored Compression」思路：在推荐/广告精排中，将相似
  candidate set 的历史请求聚类后离线构建紧凑共享上下文，在线只做一次推理，避免逐 query 重复编码，显著降低延迟（论文中 160 queries
  快 7.3×/48.7×）。

  - Shared Ranking Adapter 范式：冻结表格基础模型（如 TabPFN-3.5），只在 pairwise 偏好数据上训练轻量适配器，适合业务中已有预训练表格模型但标注数据有限的场景；Lite
  版训练免费也能接近精度，提供精度-效率折衷。

  - 对搜索/推荐中 LTR 模型选型：传统 GBDT（XGB/LightGBM/CatBoost）与 TFM 对比下，TFM-Rank 位于 accuracy-time
  Pareto 前沿，可尝试将 TFM 作为粗排或精排候选，尤其是需要上下文学习能力但受 context window 限制的批次排序场景。

  - 注意其聚类特征用的是候选特征相似度而非 query 语义相似度，这对电商中商品候选列表相似但用户意图不同的情况可能更有用，值得验证。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：表格基础模型（TFM）支持上下文学习排序，但有限 context window 阻碍大规模搜索与推荐应用。逐 query retrieval 保留局部相关性但重复编码重叠历史数据，单一共享上下文又牺牲 query 特异性。

**方法关键点**：TFM-Rank 结合三个组件：① Adaptive Query Clustering 按候选特征相似度分组历史查询；② Anchored Compression 构建紧凑可复用上下文，保留组内相关性对比；③ Shared Ranking Adapter 冻结 TFM，用 pairwise 偏好训练适配器细化预测。另提供 TFM-Rank Lite 训练免适配器版，大幅降低离线准备成本。

**关键结果**：在 8 个搜索推荐 benchmark、7 种 context budget 下，TFM-Rank 在 28 个配置中排名第一，mean NDCG@10=0.7167；TFM-Rank Lite 达 0.7082 NDCG@10 且效率更高，两者均位于 accuracy-time Pareto 前沿。使用 TabPFN-3.5 排序 160 queries 时，TFM-Rank 和 Lite 分别比逐 query retrieval 快 7.3× 和 48.7×。

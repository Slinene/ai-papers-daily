---
title: On Post-Hoc Dimensionality Reduction of Text Embeddings
title_zh: 文本嵌入的事后降维与几何保持方法
authors:
- Konstantinos Kalyfommatos
- Andrianos Michail
- Marius Huber
- Bill Psomas
- Simon Clematide
- Juri Opitz
affiliations:
- National and Kapodistrian University of Athens
- University of Zurich
- Czech Technical University in Prague
arxiv_id: '2612.29450'
url: https://arxiv.org/abs/2612.29450
pdf_url: https://arxiv.org/pdf/2612.29450
published: '2026-12-17'
collected: '2026-12-19'
category: Other
direction: 文本嵌入事后降维 · 几何保持
tags:
- text embeddings
- dimensionality reduction
- GeoPres
- linear projection
- ANN search
- efficiency
one_liner: 提出 GeoPres，一种显式保持成对距离的线性映射事后降维方法，平均显著优于现有方案
practical_value: '- 对已有商品/内容 embedding 做 GeoPres 线性投影，压缩至 32/64/128 维，可大幅减少向量存储与 ANN
  索引内存，同时保持检索/聚类性能；无需重新训练 backbone，适合快速上线。

  - 工程实现上，只需用一个校准集（如 query-item 对）训练线性映射保持成对距离；部署时增加一次矩阵乘法，可无缝接入 FAISS/HNSW，对延迟几乎没有额外影响。

  - 在电商搜索/推荐中，若面临 embedding 维度高导致 ES/向量库成本高，可先选 64-128 维做多任务折中；对 ANN 检索，优先尝试更低维度以同时改善延迟与
  recall。

  - 监控 embedding 质量时，可参考其系统比较的 tradeoff 曲线，建立维度压缩的下限标准，避免过度压缩伤害下游任务。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：文本嵌入通常有数百至上千维，给大规模检索、RAG、推荐等场景带来存储与效率压力，需要有效的事后降维方法。

**方法关键点**：系统对比多个现代 embedding backbone、压缩比和下游任务上的事后降维方法；提出 GeoPres，一种简单灵活的线性映射，直接训练以保持成对距离（spatial geometry），无需改动 backbone。实验覆盖粗粒度与细粒度分析。

**关键结果**：GeoPres 在平均性能上统计显著优于其他事后降维基线，包括更昂贵、更复杂的非事后方法；在 ANN 搜索中，降维至 16-128 维能改善 query 延迟与 recall@K 的 Pareto 前沿。

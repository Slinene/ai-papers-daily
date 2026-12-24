---
title: From Static Compression to Query-Adaptive Representation for Efficient Visual
  Document Retrieval
title_zh: 从静态压缩到查询自适应表示的高效视觉文档检索
authors:
- Ao Zhou
- Zechen Sun
- Zhiwei Jiang
- Zifeng Cheng
- Haoru Chen
- Qing Gu
affiliations:
- Nanjing University
- Soochow University
- Independent Researcher
arxiv_id: '2612.39255'
url: https://arxiv.org/abs/2612.39255
pdf_url: https://arxiv.org/pdf/2612.39255
published: '2026-12-23'
collected: '2026-12-24'
category: RAG
direction: 视觉文档检索 · 查询自适应压缩
tags:
- Visual Document Retrieval
- Multi-Vector Compression
- Query-Adaptive
- Late Interaction
- Training-Free
- Low-Rank Residual
one_liner: 提出 Query-Conditioned Reconstruction，训练-free 压缩多向量文档表示并在检索时按查询重构
practical_value: '- 多模态商品/内容多向量表示压缩：可仿照“静态代表 + 低秩残差记忆”结构，索引时只存少量代表和低秩残差，在线查询时用 query
  激活并重构，避免为每个 item 存储数百向量，同时保留查询相关细节，适合电商海量商品 embedding 存储优化。

  - 训练-free 压缩：QCR 无需重训编码器，可作为现有 embedding 服务的后处理压缩层，降低迁移成本；可用于降级线上向量索引内存、提升召回吞吐。

  - Budgeted MaxSim-coverage 选向量：在推荐/广告的多向量 late interaction 或多种表征融合中，可用预算约束贪心选互补向量子集，替代全量
  MaxSim，在有限算力下保持排序效果，可迁移到粗排/召回阶段。

  - 查询自适应专家选择思想：低秩残差组按 query 相关性激活，类似动态 MoE 路由；可将该机制用于生成式推荐或 query 改写中，对用户/场景自适应地选择不同语义子空间，提升个性化。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：视觉文档检索中，多向量模型能定位细粒度证据，但每页存储数百向量带来较大内存与计算开销。现有压缩方法在离线索引时固定页面表示，忽略不同查询关注不同语义方面，造成 query-agnostic 压缩与 query-dependent 检索之间的错配。

**方法关键点**：QCR 框架在索引阶段保留紧凑可重建的变化——用低秩残差记忆增强静态压缩代表，存储开销小；检索时按 query 相关重建潜力选择性激活差异组，重构查询条件向量，无需访问原始全量多向量表示；再用 budgeted MaxSim-coverage 目标选出互补向量子集进行 late interaction。整个框架训练-free，可直接叠加在现有多向量编码器上。

**关键结果**：在多个检索编码器与基准上，QCR 在激进压缩下显著更好地保持 Full-Index 检索质量，并改善证据检索与下游长文档问答，证明查询自适应压缩可有效缓解固定压缩的信息损失。

---
title: Learning to Walk Knowledge Graphs for Long-Document Retrieval
title_zh: 学习在知识图谱上行走以进行长文档检索
authors:
- Rahul Rampure
- Anindya Das
- Adil Ashique
- Rishabh Jain
- Sameeksha Bhatia
affiliations:
- University of Massachusetts Amherst
arxiv_id: '2612.44061'
url: https://arxiv.org/abs/2612.44061
pdf_url: https://arxiv.org/pdf/2612.44061
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: 知识图谱遍历提升长文档检索
tags:
- Long-Document Retrieval
- Knowledge Graph
- Graph Traversal
- Cross-Encoder
- RAG
- Conditional Relevance
one_liner: 提出基于知识图谱遍历的循环交叉编码器，比稠密检索提升30%召回率，恢复条件相关证据
practical_value: '- 在电商商品详情页/用户评论等多模态长文档中，可构建类似知识图谱：将商品参数、用户问答、图文分块按主题聚合为节点，关系为语义链接；用序列决策模型（如循环交叉编码器）逐步遍历图谱检索与当前查询条件相关的证据，而非独立向量相似度打分。

  - 对于推荐理由生成、商品对比或Agent辅助决策，可借鉴“路径条件化”思想：将检索过程建模为状态依赖的决策问题，每一步基于用户查询和历史路径选择下一个证据节点，从而发现低相似度但上下文相关的内容（如互补商品、搭配建议）。

  - 工程实现上，知识图谱的构建可使用LLM抽取实体和关系，并以provenance map记录chunk来源；检索时用轻量级cross-encoder做每步打分，避免对全图暴力搜索。

  - 该方法的“条件相关性”概念可迁移到广告/搜索中的长尾query改写：一个query片段可能单独不相关，但在其他上下文词出现时变得相关，可用图遍历策略挖掘组合语义。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：长文档问答往往需要跨页、表格、图片组合证据。Dense retrieval 将文档切块后独立按向量相似度排序，忽略条件相关性——某些 chunk 单独与 query 相似度低，但在其他证据的上下文中才变得相关。这导致检索遗漏关键证据，限制 RAG 答案质量。

**方法关键点**：
- 构建知识图谱：将 chunks 按主题分组为实体（topical groups），并用自由文本关系连接语义相关的组，保留 provenance map 记录 chunk 来源。
- 提出 recurrent cross-encoder 架构：在知识图谱上执行序列遍历，每一步输入原始查询和已走过的路径，输出下一步应访问的节点。该策略通过学习而非简单相似度排名，能显式建模条件相关性。
- 检索过程相当于一个决策问题：状态是当前路径和查询，动作是选择下一个实体，从而逐步收集证据。

**关键结果**：在公开长文档检索基准上，该方法比 dense retrieval 和 graph-augmented retriever 的 recall 提升 30%，证明学习遍历能恢复相似度检索遗漏的条件相关证据。

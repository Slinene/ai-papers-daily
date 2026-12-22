---
title: 'HyperGNN-RAG: Learning Hypergraph Retrieval via Higher-Order Message Passing'
title_zh: 超图神经网络RAG：通过高阶消息传递学习超图检索
authors:
- Ruoxiao Sun
- Xiaobao Wang
- Zhiliang Xia
- Bingdao Feng
- Dongxiao He
- Longbiao Wang
affiliations:
- Tianjin Key Laboratory of Cognitive Computing and Application, School of Artificial
  Intelligence, Tianjin University
- School of Computer Science and Technology, Tianjin University
arxiv_id: '2612.34002'
url: https://arxiv.org/abs/2612.34002
pdf_url: https://arxiv.org/pdf/2612.34002
published: '2026-12-21'
collected: '2026-12-22'
category: RAG
direction: RAG · 超图检索 · 多跳问答
tags:
- Hypergraph RAG
- Higher-Order Message Passing
- Multi-hop QA
- GraphRAG
- Learnable Retrieval
- Noise Reduction
one_liner: 提出HyperGNN-RAG，将超图作为可学习检索空间，通过多视角高阶消息传递抑制检索噪声并提升多跳证据发现
practical_value: '- 电商搜索/推荐中，商品、类目、属性、query 常构成高阶共现关系（如同一会话共点击、同一主题词集合），用超图替代普通图可捕获这些高阶语义，减少成对关系噪声。可将超边权重设为可学习，并随
  query 动态调整，实现检索注意力机制。

  - 在 RAG 架构里，把文档和实体统一建模到同一超图空间，用 HyperGNN 做检索器，融合 query/实体/超边/拓扑四类信息进行消息传递，能自动过滤无关证据，降低上下文污染——适合电商知识库问答或多跳商品信息查询。

  - 多跳证据发现能力可迁移到个性化推荐解释或多步购物路径生成（如“适合送父母的礼物”跨品类检索）。工程上可离线构建商品-属性-类目超图，在线通过 GNN 前向传播获取实体重要性，并与向量检索结合做粗排+精排。

  - 对 Agent 场景，超图检索可用于建模工具调用序列或外部知识库中的高阶依赖，提升多跳工具选择和检索质量。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：GraphRAG 利用结构化知识支持多跳检索，但现有超图 RAG 方法把超图当作静态结构载体，而非可学习检索空间，难以区分哪些实体和超边应参与检索以及如何传播信息，导致无关信息与有用证据一起传播，积累检索噪声，削弱多跳证据发现。

方法关键点：提出 HyperGNN-RAG，在统一超图空间联合建模实体与文档，以 HyperGNN 作为核心检索器。通过多视角高阶消息传递，融合查询语义、实体语义、超边语义和超图拓扑，自动识别信息性实体和超边，学习高阶传播，提升相关证据与检索噪声的可分性。

结果：在多个多跳问答基准上，HyperGNN-RAG 在检索和问答任务中均超过现有 SOTA 基线，验证了可学习超图检索的有效性。

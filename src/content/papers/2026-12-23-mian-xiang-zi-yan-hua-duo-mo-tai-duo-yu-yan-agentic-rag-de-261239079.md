---
title: Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic
  RAG
title_zh: 面向自演化多模态多语言 Agentic RAG 的因果超图记忆
authors:
- Tendai Mukande
- Blessed Ziyambe
- Ruvimbo Maud Munetsi
- Noel O'Connor
affiliations:
- Rinn Artificial Intelligence
- Dublin City University
- University of Johannesburg
- Harare Institute of Technology
arxiv_id: '2612.39079'
url: https://arxiv.org/abs/2612.39079
pdf_url: https://arxiv.org/pdf/2612.39079
published: '2026-12-23'
collected: '2026-12-24'
category: RAG
direction: Agentic RAG · 超图记忆 · 多模态多语言
tags:
- RAG
- Hypergraph
- Multimodal
- Multilingual
- Agentic
- Self-evolving
one_liner: 提出因果超图记忆框架 RM3CHM，建模多模态多语言高阶关系并支持自演化检索增强
practical_value: '- 在电商多模态商品检索中，用超图（hyperedge 连接 query、图片、文本描述、语言标识）替代逐对相似度，可捕捉“同一会话/同一商品簇”中的高阶共现关系，适合召回层或
  RAG 记忆库。

  - 自演化机制可把用户点击、加购、购买作为反馈信号，对超图边权做增量更新，无需全量重训；这类似在线学习，能快速适应爆品、季节趋势和用户兴趣漂移。

  - 小语种市场场景下，可利用跨语言超图传播，用高资源语言标注辅助低资源语言检索；低资源语言商品描述往往稀疏，借鉴其多语言实体对齐思路可缓解冷启动。

  - Agentic RAG 检索记忆可设计为可被 agent 读写的超图存储，而非静态向量索引，支持多跳推理、因果归因和主动更新，适合对话式推荐中的查询扩展与解释生成。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**
现有多模态多语言 RAG（MMRAG）主要依赖 pairwise 相似度和静态记忆，难以捕获实体、模态、语言之间的高阶关系，也难适应知识演化，尤其对低资源语言表现差。

**方法关键点**
提出 RM3CHM，一个因果超图记忆框架。核心是把文档、图像、实体、语言等作为节点，用超边连接多个节点以建模高阶共现关系；同时引入因果结构，使记忆能随新数据自演化，而不是一次性静态索引。该记忆被集成到 agentic RAG 流程中，支持多模态多语言检索和生成。

**关键结果**
实验表明 RM3CHM 在检索和生成两个维度上均优于现有 SOTA 基线，验证了因果超图记忆在自演化 MMRAG 中的有效性。论文未给出具体数值，但结论强调其在高阶关系建模和低资源语言场景下的潜力。

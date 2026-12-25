---
title: 'GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard
  Search Engine'
title_zh: 无图数据库的 GraphRAG：标准搜索引擎上的双索引三元组检索
authors:
- Yeongji Noh
- Mintae Kim
- Youngsub Han
- Byoung-Ki Jeon
- Sangyeob Lee
affiliations:
- LG Uplus, Seoul, South Korea
arxiv_id: '2612.40121'
url: https://arxiv.org/abs/2612.40121
pdf_url: https://arxiv.org/pdf/2612.40121
published: '2026-12-24'
collected: '2026-12-25'
category: RAG
direction: RAG 检索优化 · 双索引三元组
tags:
- RAG
- GraphRAG
- triplet retrieval
- hybrid search
- BM25
- reranker
one_liner: 在标准搜索引擎中把 LLM 抽取的三元组作为第二索引，无需图数据库即可获得 GraphRAG 式增益
practical_value: '- 在已有 BM25 + dense + reranker 的电商搜索/客服知识库 RAG 中，可低成本添加 LLM 三元组第二索引，不引入图数据库与图遍历，复用现有检索链路即可获得多跳事实补全。

  - 关键工程决策是“独立索引”而非“inline 回原文”：商品规格、卖点、属性关系等结构化事实单独建索引，避免稀释原文 BM25 信号；这一条可直接复用到商品文档、客服问答、知识库。

  - 收益并非普适：ESCI 等语料出现轻微负增益，落地前应建立业务 gold query set（如售后多跳问题、选品比较问题）做离线 recall@10 /
  最终答案准确率评估，并对复杂 query 定向启用第二索引。

  - 延迟增量仅 0.3–0.9%，可考虑线上 A/B；若面向 Agent 多跳推理（跨文档商品/活动/售后信息），三元组独立索引更值得优先尝试。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：生产 RAG 团队常因已有文本搜索引擎而不愿引入图数据库，但希望获得 GraphRAG 的多跳检索增益。本文验证把 LLM 抽取的 (S,R,O) 三元组作为第二索引存入同一搜索引擎，复用 BM25+dense+reranker 混合流程。

**方法**：对文档抽取三元组，不建图、不做图遍历；对比三元组 inline 进文档正文与独立建 index 两种形式。独立索引与原文索引一起参与同一混合检索和 rerank，结果拼接给答案 LLM。

**结果**：在真实 26K 韩语客服文档固定快照上，独立索引 recall@10 提升 +9.1pp，而 inline 反而低于纯文本 baseline。Token-matched 控制下 5 个语料中 4 个提升，ESCI 下降 0.69pp。工业语料 4 次 GPT-5.1 答案准确率平均 +4.6pp，每次为正；6 个 open-weights 平均 +3.9pp（sign test p=0.13）。MultiHop-RAG 相对 HippoRAG2 端到端 +1.82pp/+4.83pp，HotpotQA 无端到端增益。检索延迟仅 +0.3–0.9%。

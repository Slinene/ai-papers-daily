---
title: 'ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented
  Generation'
title_zh: ThreadAtlas：保留溯源的知识图谱 RAG 框架
authors:
- Justin Hoffman
- Xing Fang
affiliations:
- School of Information Technology, Illinois State University
arxiv_id: '2612.33760'
url: https://arxiv.org/abs/2612.33760
pdf_url: https://arxiv.org/pdf/2612.33760
published: '2026-12-21'
collected: '2026-12-22'
category: RAG
direction: GraphRAG · 溯源保留知识图谱
tags:
- RAG
- Knowledge Graph
- Provenance
- GraphRAG
- Evidence Representation
one_liner: 保留文档所有权与逐字引文锚定的知识图谱 RAG，凭可审计证据表示超越深度图遍历
practical_value: '- 在电商知识图谱或商品/评论 RAG 中，避免将不同渠道的实体描述合并成单一节点，因为会切断属性声明与原始评论/详情页的关联。可借鉴
  ThreadAtlas：来源文档拥有实体和事实，跨文档共指用无声明父节点关联，保留逐字事实供追溯。

  - 检索阶段不必追求多跳图遍历：该文多跳遍历只带来 0.2 点提升。工程上优先做一阶身份/结构链接扩展，并把源片段和记录一起打包进上下文，这对提升可验证性和准确率更划算，也降低时延。

  - 所有模型生成的抽取事实、引用片段应程序化锚定到原文偏移，支持点击跳转审计；在广告文案生成、用户评价总结、Agent 记忆等对合规与事实核验要求高的场景可直接复用。

  - wiki 式可视化审计视图对业务运营很实用：让运营/审核人员能快速定位任何实体或声明对应的原始来源，减少人工核查成本。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：图RAG中模型抽取事实、合并实体、生成摘要常将声明与原始证据割裂，导致模型与人工难以验证。
方法：ThreadAtlas 采用溯源保留架构：每个文档持有自己的实体、叙述与逐字事实，引文程序化锚定到源文本；通过无声明（claim-free）父节点链接跨文档共指实体，但不断开断言与来源的绑定。检索时融合稠密与关键词搜索图记录和原始文本，并沿身份与结构链接做一阶扩展，把记录连同源片段打包进入上下文；同时以 wiki 形式展示，支持逐实体/逐声明溯源审计。
结果：在 LongMemEval 2k token 预算下，隔离历史任务比标准 RAG 高 3.8 点；在 24,071 篇池化文档设置中达 45.2% vs 33.6%（+11.6 点），超过标准 RAG 六倍上下文预算。混合文本搜索无额外收益，多跳遍历仅 +0.2 点。在 OmniMemEval 与 GraphRAG-Bench 各协议上分别取得 88.90%（LoCoMo）、87.00%（LongMemEval）、64.34（Novel）、74.37（Medical）。结论：图RAG的增益主要来自可审计证据表示，而非遍历深度。

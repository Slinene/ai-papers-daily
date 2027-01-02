---
title: 'AMIS: Advanced Metadata Intelligent System'
title_zh: AMIS：面向数字人文的高级元数据智能系统
authors:
- Ala Eddine Laouir
- Fatiha Idmhand
- Sabine Loudcher
- Melanie Bouland
- Andres Echavarria Pelaez
- Ioana Galleron
- Ameni Guizani
- Roxana Patras
- Constantin Rachita
- Simone Rebora
affiliations:
- CNRS, Consortium-HN ARIANE
- Institut des Textes et Manuscrits Modernes, Université de Poitiers
- ERIC, Université Lyon 2
- LATTICE, Université Sorbonne Nouvelle
- Universitatea “Alexandru Ioan Cuza”, Iaşi
arxiv_id: '2612.50827'
url: https://arxiv.org/abs/2612.50827
pdf_url: https://arxiv.org/pdf/2612.50827
published: '2026-12-31'
collected: '2027-01-02'
category: LLM
direction: LLM 本体引导元数据生成
tags:
- LLM
- Ontology-Guided Reasoning
- RAG
- Metadata Extraction
- Human-in-the-loop
one_liner: 以本体 CAO_CRM 作为推理结构，结合 RAG 与人在回路，用小型开放模型达到 90.4% 元数据生成准确率
practical_value: '- 本体驱动的多步分解：把复杂抽取任务按本体实体的依赖顺序拆成多个 LLM 调用，每步只问一个明确语义单元，能降低小模型负担；电商商品属性抽取可定义类目本体（材质、风格、适用场景）按序填充。

  - 人在回路放在关键决策点：仅对低置信度或高影响字段让用户确认，减少人工成本且保持可控；可用于广告文案审核、搜索 query 改写的高风险项。

  - RAG 外部知识增强：当文档本身信息不足时，从外部检索补全属性，适合电商新品冷启动——从百科、评论、行业库检索补充商品属性。

  - 小型开源模型 + 结构化提示可达到高准确率：本体设计合理时不必用超大模型，可降低推理成本；适用于长尾 query 理解、语义分类等任务。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：数字人文文献的元数据描述仍以手工为主，耗时且不一致；现有自动化方法假设文档本身包含待抽取元数据，对文学、历史对象并不成立。

方法关键点：
- 以 CAO_CRM 本体作为推理结构，而非仅作输出 schema：每个语义实体、属性及生命周期顺序决定 LLM 被问什么、按什么顺序、提供什么上下文。
- 人在回路设计，每个决策保留给用户确认。
- 集成多种 RAG 机制，从外部来源增强元数据信息。
- 使用小型开放权重模型完成推理。

关键结果：
- 在相关评测上达到 90.4% 准确率，证明小型模型配合本体引导与 RAG 可支撑复杂元数据生成任务。

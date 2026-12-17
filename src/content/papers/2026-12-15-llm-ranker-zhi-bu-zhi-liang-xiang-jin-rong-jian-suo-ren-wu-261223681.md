---
title: Are LLM Rankers Worth It? Compact Fine-Tuned Rankers on Two Financial Retrieval
  Tasks
title_zh: LLM Ranker 值不值？两项金融检索任务上的紧凑微调重排器
authors:
- Yuzhen Hu
- Duy Tuong Phuoc Pham
- Kikwang Kim
affiliations:
- University of Houston
arxiv_id: '2612.23681'
url: https://arxiv.org/abs/2612.23681
pdf_url: https://arxiv.org/pdf/2612.23681
published: '2026-12-15'
collected: '2026-12-17'
category: RAG
direction: 信息检索重排 · 小模型 vs LLM 成本效益
tags:
- LLM rankers
- MiniLM
- cross-encoder
- financial retrieval
- cost-efficiency
- relevance supervision
one_liner: 小模型交叉编码器在标注充分时能以低成本匹敌 LLM 重排，金融检索两任务验证
practical_value: '- 在电商搜索/推荐 RAG 中，若候选集已由强召回保证且有人工/点击标注，优先训练 MiniLM 类 cross-encoder
  做精排，成本与延迟远低于 GPT-5 类 LLM reranker，且输出确定性更强，便于线上回归。

  - 判断 LLM reranker 是否值得，先分析两个指标：候选集证据覆盖率（top-K 召回里是否包含相关物品/文档）和标注密度。若 top-100 中 25%
  query 无相关、98.7% 候选无标签，LLM 零样本优势可能被高估，应先换更强 embedding 召回，而非调 LLM。

  - 论文中 PRISM 的 FiQA 提升主要来自 OpenAI text embeddings 召回而非 GPT-5 重排，提示我们做消融：把「更强召回 +
  旧精排」和「旧召回 + LLM精排」分开评估，别把召回增益归因给 LLM。

  - FinAgentBench 的三模型 MiniLM pipeline 表明：用多个 compact 模型 ensemble 做 deterministic
  scoring，可在领域检索 benchmark 超过昂贵 LLM pipeline，适合高 QPS、成本敏感的线上业务；可尝试 3-5 个小模型集成替代单一大模型重排。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：金融文档检索中，LLM 重排虽灵活但查询时推理成本高、输出不稳定，是否一定要用 LLM？  
方法关键点：在两个金融检索 benchmark 上对比 MiniLM 紧凑交叉编码器微调与 LLM pipeline；FiQA 开放语料，FinAgentBench 限定单份财报且每条 passage 有专家标注。  
关键结果：FiQA 上 MiniLM 微调 nDCG@10 仅从 0.347 到 0.351，提升有限；测试集 25% query 的 BM25 top100 无相关文档，98.7% 候选无标签，PRISM 的增益主要来自更强的 OpenAI embedding 召回而非 GPT-5 重排。FinAgentBench 上三模型 MiniLM pipeline 排名第2/50（0.723 nDCG@5），超过 PRISM（0.712），且确定性输出、无每查询 $0.146 API 成本。结论：LLM 重排价值取决于证据可达性与标注质量；标注可靠时，离线学习相关性的小模型可匹敌昂贵查询时推理。

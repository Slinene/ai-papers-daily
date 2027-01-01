---
title: 'Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning'
title_zh: Sapience：面向长上下文推理与持续学习的混合架构
authors:
- Oliver Zahn
affiliations:
- Sapience Labs
arxiv_id: '2612.51130'
url: https://arxiv.org/abs/2612.51130
pdf_url: https://arxiv.org/pdf/2612.51130
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM 记忆增强与持续学习
tags:
- Long-Context
- Continual Learning
- Memory-Augmented LLM
- Versioned Store
- RAG
- Replay
one_liner: 提出可替换 transformer 与版本化事实存储协同的架构，显著提升长上下文推理并缓解持续学习遗忘
practical_value: '- **版本化事实存储**：在电商/推荐场景中，商品属性、价格、库存等频繁更新，可借鉴 store 记录“哪个值替换了哪个”的机制，在检索或生成时优先使用当前有效事实，避免输出过时信息（论文显示回答准确率提升
  +40.4pp）。

  - **事实抽取 + 选择性检索替代长上下文**：对于长对话历史或用户行为序列，在 ingest 阶段先抽取关键事实，再按查询选择少量相关事实（~700 tokens），可大幅降低
  LLM 调用成本，同时保持或提升效果（3-hop 准确率从 34.4% 提升到 66.7%）。

  - **持续学习中的 replay 策略**：模型定期更新时，从版本化 store 中仅重放当前有效的事实（而非全部历史数据），可显著减少灾难性遗忘（减少 47.0pp），且不损害新知识学习，适用于推荐模型或
  Agent 策略的在线更新。

  - **记忆路由**：不是所有查询都需要长记忆，按查询动态决定是否启用记忆特征，可避免性能损失（论文中始终开启记忆导致 P@1 下降 47.2pp，而路由提升
  13-31pp）。在对话式推荐或 Agent 中，可以根据任务类型决定是否调用记忆模块。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：前沿模型通过扩大上下文窗口处理长输入，但互补学习系统理论认为单一 transformer 不足以同时支持快速情景回忆和慢速泛化，需要类似海马体与皮层的双系统。

**方法关键点**：Sapience 架构采用可替换的 transformer reader 与持久化版本化 store 协同。store 保留已读内容，记录事实替换关系，针对每个查询选择少量相关事实，并提供权重更新材料。架构承担长上下文选择与扩展负载，reader 决定绝对精度水平。

**关键结果数字**：固定 reader，用约 700 tokens 替代约 959K tokens 原始窗口，3-hop 准确率从 34.4% 提升至 66.7%；增益主要来自 ingest 阶段事实提取（提供全部提取事实 67.8%，BM25+稠密检索 60.0%，与 store 差异不显著）。选择在 2M 到 1B tokens 历史保持约 82% 准确率。利用版本替换记录在真实 Wikipedia 修订历史上比朴素相关检索高 +40.4pp。两阶段 LoRA 适配中，从 store 重放当前事实减少遗忘 47.0pp，且不损害新领域习得（+6.7pp 点估计）。通用重放保留过时值（14/81 被取代探针），仅重放 store 标记为当前的事实降为 0/81。在 RULER 128K 的 11 个检索类任务上，选择与全文阅读持平或领先（+3.9 分）。消融显示，六个脑启发记忆特征始终开启导致 P@1 最多下降 47.2pp，而按查询路由提升 13-31pp。

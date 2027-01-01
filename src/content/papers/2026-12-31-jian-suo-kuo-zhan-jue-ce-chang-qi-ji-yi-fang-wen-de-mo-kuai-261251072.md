---
title: 'Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory
  Access'
title_zh: 检索、扩展、决策：长期记忆访问的模块化设计框架
authors:
- Achira Lin
- Chao Zhang
affiliations:
- Tsinghua University
arxiv_id: '2612.51072'
url: https://arxiv.org/abs/2612.51072
pdf_url: https://arxiv.org/pdf/2612.51072
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 长期记忆访问模块化设计
tags:
- Long-term memory
- LLM Agents
- Modular design
- Retrieval
- RAG
one_liner: 提出RED框架，将长期记忆访问拆分为可独立设计与复用的检索、扩展、决策三模块，组合优化QA并大幅降低API成本
practical_value: '- 将 Agent 记忆/RAG 流水线拆成 Retrieve、Expand、Decide 三个可独立替换的模块，分别负责候选召回、上下文扩展、最终信息取舍；这样各团队可并行优化，也避免整体调
  prompt 的不可控。

  - 评估时不要只盯 QA 准确率：在固定上游输入下分别测量候选池完整性与最终交付完整性，能快速定位是检索漏召回、扩展不足还是决策错误，避免指标纠缠误导迭代。

  - 多跳/需要多步推理的电商场景（如“买过A类商品且最近浏览过B品牌的用户可能对C感兴趣”）中，Expand 环节采用 ReFind 式关联扩展通常比单纯加深检索更有效；可优先在扩展模块引入实体/关系图谱或迭代查询。

  - 模块化组合能直接降低线上 API 成本：用轻量组件替换原生系统可削减 build-and-query API 调用（论文中 >92%），按查询类型/多跳比例选择
  RED-Compose 或 RED-Direct 类架构，平衡效果与成本。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：长期记忆系统已超越单步检索，但检索器几乎是唯一可复用组件，各系统的强机制无法协同工作。

**方法**：提出 RED 框架，按输入消耗与输出目的将记忆访问划分为 Retrieve（R）、Expand（E）、Decide（D）三个可独立设计、可复用单元。评估相应分层：在固定上游输入上测量候选池完整性与最终交付完整性，而非只依赖 QA 准确率，以区分各阶段贡献。

**结果**：用 RED 重设计 HippoRAG 2 和 SimpleMem 后，QA 超过原生系统，且 build-and-query API 成本降低 92% 以上。18 个单次跨系统组合中，R/E/D 主效应解释 88.8% 的交付方差；ReFind 式扩展在多跳查询上始终优于加深检索。在决策单元比较 pointwise reranker、SetR 式提示与决策模型，指导构建 RED-Compose（适合多跳密集）和 RED-Direct（适合多跳较少）。在 469 题套件上均超过三个原生基线；在扩充 997 题 LoCoMo 上，RED-Compose 领先所有原生基线，将 SimpleMem 前沿读取器成本降低 56%，在 280 个多跳项上提升 5.7–8.2 pp。

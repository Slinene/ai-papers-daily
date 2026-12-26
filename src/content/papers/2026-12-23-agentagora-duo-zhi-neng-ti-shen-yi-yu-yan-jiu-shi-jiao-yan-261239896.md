---
title: 'AgentAgora: Evolving Perspectives through Multi-Agent Deliberation for Research
  Ideation'
title_zh: AgentAgora：多智能体审议与研究视角演化
authors:
- Youngseung 'Noah' Jeon
- Kat Limqueco
- Benjamin Garcia
- April Yi Wang
- Xiang 'Anthony' Chen
affiliations:
- University of California, Los Angeles
- ETH Zürich
arxiv_id: '2612.39896'
url: https://arxiv.org/abs/2612.39896
pdf_url: https://arxiv.org/pdf/2612.39896
published: '2026-12-23'
collected: '2026-12-26'
category: MultiAgent
direction: 多智能体协作与视角演化
tags:
- Multi-Agent Systems
- Research Ideation
- Perspective Evolution
- LLM Deliberation
- Human-AI Collaboration
one_liner: 交互式多智能体系统通过文献视角形成、审议与演化提升研究假设合理性与发散收敛思维
practical_value: '- 把“文献聚类形成视角”迁移到电商场景：用商品评论、竞品报告、用户研究数据聚类出不同策略视角（功能、价格、情感、场景），让多个
  agent 各自负责一种 framing，用于生成推荐理由、广告文案或选品策略，而不是单一 agent 统一生成。

  - 多线程审议 + 结构化 synthesis（Hypothesis/Insights/Agreement/Disagreement/Open question）可直接复用到
  A/B 测试假设生成、搜索 query 拓展 brainstorm：让多 agent 先沿不同视角发散成 thread，再收敛成可执行的 working doc。

  - 视角演化机制可借鉴：每轮讨论后将共识/分歧反馈更新 agent 的 perspective 和后续问题，保持多轮迭代的上下文一致性，适用于多轮推荐策略优化或广告
  campaign 的自动迭代。

  - 交互界面把每个 perspective 拆成可 inspect 的元素（Framing, Scope, Explanation, Approach, Significance），工程上可用结构化
  schema 约束 agent 输出，便于用户修正/接受/拒绝，降低审阅成本。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

**动机**
研究构思需要多视角碰撞，现有多智能体系统虽引入多样视角，但用户难以理解视角如何形成、如何贡献想法、如何演化。

**方法关键点**
AgentAgora 通过三个组件解决：
1. **Perspective Formation**：从文献聚类构建视角，每个视角包含 Framing、Position、Scope、Explanation、Approach、Significance 等可检查元素；
2. **Perspective-Guided Deliberation**：研究者开启多个讨论 thread，每个视角推荐话题，agent 围绕视角发言并生成 working synthesis（hypothesis、insights、agreement/disagreement/open question）；
3. **Perspective Evolution**：将 synthesis 并行反馈到工作文档集成、视角元素反思、新 thread 探索，实现迭代。

**关键结果**
两项被试内实验（N=18），对照 group-chat 和 persona-based 基线，AgentAgora 提升假设合理性、收敛与发散思维，同时降低心理需求。

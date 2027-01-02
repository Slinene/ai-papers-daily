---
title: 'CAWSA: Learning Robust Token-Probability Aggregation for Long-Form LLM Uncertainty'
title_zh: CAWSA：学习鲁棒的 token 概率聚合用于长文本 LLM 不确定性
authors:
- Gaia Shen
- Lihu Chen
- Joe Stacey
affiliations:
- Imperial College London
- Inria Saclay
- University of Sheffield
arxiv_id: '2612.50922'
url: https://arxiv.org/abs/2612.50922
pdf_url: https://arxiv.org/pdf/2612.50922
published: '2026-12-31'
collected: '2027-01-02'
category: LLM
direction: LLM 不确定性量化 · token 概率聚合
tags:
- Uncertainty Quantification
- Token Probability Aggregation
- Hidden States
- OOD Generalization
- Long-Form Generation
- PRR
one_liner: 提出 CAWSA，用隐状态学习 token 概率聚合权重，在长文本 OOD 上优于无监督聚合与 probe
practical_value: '- 在电商/广告的 LLM 长文本生成场景（商品描述、推荐理由、客服回复）中，可用 CAWSA 作为轻量不确定性打分器，自动触发重写、人工审核或降级策略，降低线上风险。

  - 借鉴「保留 token probability 为底层信号，仅从 hidden states 学习聚合权重」的思路，用少量标注数据训练一个轻量聚合头，比纯手工聚合规则更鲁棒，且推理开销低，可快速集成到现有
  UQ 链路。

  - CAWSA 可与已有的 hidden-state probe 混合成 hybrid UQ，获得更强的 OOD 泛化；工程上可把 token-probability
  组件替换为 CAWSA 并保留 probe，提升长文本生成质检的稳定性。

  - 对于生成式推荐/文案生成中的置信度估计，OOD 泛化能力（跨任务迁移）比 ID 表现更重要，应优先考察跨任务 OOD 指标而非仅看同分布效果。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：长文本 LLM 生成的不确定性信号分散在大量 token 上，无监督 token 概率聚合在短文本上有效，但长文本上无固定聚合规则能跨任务/模型通用；有监督 hidden-state probe 在分布内表现好，但 OOD 退化快。需要一种既能保留 token 概率信号、又能学习聚合的中间方法。

**方法关键点**：提出 CAWSA（Constrained Activation-Weighted Surprisal Aggregation），保留 token probabilities 作为底层不确定性信号，但利用 hidden states 学习如何聚合这些 surprisal 为一个鲁棒不确定性分数；仅学习聚合权重，模型结构轻量。CAWSA 可作为现有 hybrid 方法中的 token-probability 组件，与 hidden-state probe 结合。同时提出 ProbeDriftLong 评估框架，覆盖跨 QA、摘要、事实写作等 OOD 设置。

**关键结果**：CAWSA 在三种模型上，ID 和 mean OOD 均优于所有 training-free 概率基 baseline；与 hidden-state probe 结合后取得所有方法中最高的 mean OOD 性能，相比最强 probe baseline 提升 8%（PRR 0.308 → 0.333）。

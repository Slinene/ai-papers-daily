---
title: 'Disagree to Deploy: Discordance Retrieval for Sparse Evaluation of LLMs'
title_zh: 不一致检索用于LLM稀疏评估
authors:
- Yanchao Li
- Jiaqing Xie
- Yusu Zhang
- Yi Ban
- Ben Gao
- xin chen
- Bo Chen
- Tianfan Fu
- Zhongyu Huang
affiliations:
- Nanjing University
- Shanghai Artificial Intelligence Laboratory
- Suzhou Laboratory
arxiv_id: '2612.25779'
url: https://arxiv.org/abs/2612.25779
pdf_url: https://arxiv.org/pdf/2612.25779
published: '2026-12-16'
collected: '2026-12-17'
category: Eval
direction: LLM 稀疏评估 · 检索偏差纠正
tags:
- LLM Evaluation
- Sparse Evaluation
- Retrieval
- Bias Correction
- Leaderboard
one_liner: 通过检索相似历史模型的不一致而非绝对分数，缓解稀疏评估对强新模型的低估
practical_value: '- 在筛选用于 query 改写、排序特征生成或 Agent 工具调用的候选 LLM 时，线上全量 A/B 成本高，可基于历史
  leaderboard 记录 + 少量当前模型答案做稀疏评分，优先部署真正强的新模型。

  - 借鉴 discordance retrieval 的核心 trick：不要检索相似模型的绝对分数，而是检索它们相对基准的残差/偏差，能明显降低对能力跃迁模型的系统性低估，适合生成式推荐、语义
  ID 等新范式的强模型发现。

  - 把公共评测和内部离线评测统一看作 evaluation memory，用当前模型少量结果动态学习信任权重，不必为每次发版维护完整评测集，节省数倍工程预算。

  - 工程上注意：让模型自选问题的方案在端到端组合时成本可能几倍于论文报告值，DiscoRD 的固定问题预算更可控，便于部署前的模型 roll-out 决策。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

### 动机
全量评测每个新 LLM 成本高昂，稀疏评估用少量问题估计完整分数，依赖公开 leaderboard 的历史模型记录。但现有方法检索相似历史模型的分数，导致估计偏向旧模型，系统性低估强新模型。

### 方法关键点
- 作者将偏差归因于“检索相似模型的绝对分数”，并提出检索其 discordance（不一致/修正量），即历史模型相对某基准的残差。
- 提出 DiscoRD 框架：把公共 leaderboard 当作 evaluation memory，对新模型少量答案计算 discordance，并学习相似历史模型的不一致在多大程度上可信。
- 通过理论分析和实验证明，retrieving corrections 比 retrieving scores 更能识别超越历史分布的强模型。

### 关键结果
在 Open LLM Leaderboard、WILD、DataDecide、AlpacaEval 四组 benchmark 上，DiscoRD 几乎在所有设置下都比 12 个基线更准确，对强模型的排序更可靠；信任 discordance 还能提升其他已发布方法。此外，自选问题的组合方法实际成本是报告预算的数倍，而 DiscoRD 在同等成本下精度更高。

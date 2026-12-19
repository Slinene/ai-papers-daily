---
title: 'N-of-1 Surrogacy: Evaluating and Learning Surrogate Maps for Individual-level
  Treatment Decisions'
title_zh: N-of-1 代理性：个体化治疗决策的代理映射评估与学习
authors:
- Julia Kostin
- Christina Heinze-Deml
- Felix Schur
- Guillermo Sapiro
- Andrew C. Miller
- Sorawit Saengkyongam
affiliations:
- ETH Zurich
- Apple
arxiv_id: '2612.26783'
url: https://arxiv.org/abs/2612.26783
pdf_url: https://arxiv.org/pdf/2612.26783
published: '2026-12-16'
collected: '2026-12-19'
category: Other
direction: 个体化因果推断 · N-of-1 设计
tags:
- N-of-1
- Surrogate outcomes
- Causal inference
- Personalized treatment
- Regret estimation
one_liner: 提出基于遗憾的个体层面代理指标评估框架，并给出可识别性条件与估计方法
practical_value: '- 在推荐系统中，当长期目标（如留存、LTV）难以实时获取时，常使用点击率等中间指标作为代理。借鉴本文的个体层面遗憾评估，可以评估某个代理指标是否在个体层面导致正确决策，而非仅依赖群体平均相关性。具体可利用历史数据或模拟，估计使用该代理做决策的个体遗憾，识别对某些用户群体不合适的代理。

  - 文中讨论从数据中学习 surrogate map 的方法，可以用于优化从中间信号到决策的映射，而不仅使用原始中间信号。在电商场景中，可学习一个将短期行为（如浏览、加购）映射到最优推荐动作的模型，以最小化个体遗憾为目标训练，提升个性化决策质量。

  - N-of-1 实验设计思想可迁移到在线个性化策略评估：对单个用户进行随机化干预，但面临数据稀疏问题。论文的 outcome imputation 和可识别性假设可启发处理单用户少量观测下的因果推断，为构建更稳健的个体级实验评估提供思路。'
score: 6
source: arxiv-stat.ML
depth: abstract
---

动机：N-of-1 试验是个体化治疗决策的金标准，但主要结局往往延迟、昂贵且只能观测一次，导致无法获得个体的反事实结果。此时需依赖中间测量（surrogate outcomes）做决策，但现有代理框架仅在群体平均效应上验证有效性，不能保证个体层面决策正确。

方法关键点：将个体层面代理性形式化为由 surrogate map（中间测量到决策的映射）诱导的治疗策略的遗憾（regret）。由于个体遗憾依赖不可观测的反事实结果，提出基于 outcome imputation 的评估框架，并在适当假设下证明个体遗憾的可识别性。进一步给出估计量，利用观测数据估计 surrogate map 的个体遗憾；同时讨论在何种条件下以及如何从数据中学习 surrogate map。

结果：在控制实验中验证了评估流程的有限样本行为以及在假设违背时的表现；将框架应用于大规模可穿戴健康研究纵向数据，评估固定生物标志物和学习到的 surrogate maps 作为体育活动变化对心血管代谢疾病发病影响的个体层面代理指标。

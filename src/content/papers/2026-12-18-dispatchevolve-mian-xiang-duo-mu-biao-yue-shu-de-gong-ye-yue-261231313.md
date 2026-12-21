---
title: 'DispatchEvolve: Autonomous Policy Evolution for Industrial Ride-Hailing Dispatch
  Engines with Multi-Objective Constraints'
title_zh: DispatchEvolve：面向多目标约束的工业网约车派单引擎自主策略进化
authors:
- Zirui Yuan
- Tongfei Lyu
- Kai Wan
- Xu Liu
- Zhui Sun
- Zihao Lu
- Li Ma
- Hao Liu
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
- Didichuxing Co., Ltd.
arxiv_id: '2612.31313'
url: https://arxiv.org/abs/2612.31313
pdf_url: https://arxiv.org/pdf/2612.31313
published: '2026-12-18'
collected: '2026-12-21'
category: Other
direction: 派单策略自动进化 · 多目标约束优化
tags:
- Dispatch
- Multi-Objective Optimization
- Policy Evolution
- Pareto Optimization
- Offline Replay
- A-B Testing
one_liner: DispatchEvolve 以轨迹回放定位场景机会、Pareto 集成全局可行策略，实现多目标派单引擎自动进化
practical_value: '- 局部场景优化而非全局改模型：通过决策轨迹和离线回放定位具体场景的优化机会（如大促、新客、低活跃），只进化相关策略并加局部 guardrails，降低对成熟推荐/排序目标的回归风险；适合在排序重排层做小步迭代。

  - 多目标冲突用 Pareto 集成与跨轮档案：候选策略先局部生成，再组合为完整引擎评估，维护全局可行 Pareto 集合；电商推荐多目标（CTR/GMV/时长/客诉）可复用“局部候选
  + 全局组合 + 可行性过滤”的搜索范式，避免局部最优互相冲突。

  - 用历史 A/B 记录训练离线评估器：从 Pareto 档案中筛选下一轮线上配置，减少昂贵线上实验；推荐团队可构建基于历史实验结果的元评估器，对召回/排序配置组合做预算约束下的排序，优先选择能同时提升多指标的配置。

  - 约束护栏与可行率指标：以“可行提升”作为统一预算口径，要求候选在所有目标上不回退；线上全目标正向的评估方式可迁移到电商广告策略迭代，避免单指标提升但整体体验受损。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：网约车派单引擎需在多个耦合业务目标下持续适应供需变化。人工专家改引擎链路昂贵，整引擎修改常带来回归，正向信号稀疏；残余收益集中在特定运营场景，但不知道改哪个场景和策略，局部有效改动集成后也常冲突。
**方法**：DispatchEvolve 将该问题建模为约束多目标派单引擎进化。每轮先基于决策轨迹和 replay 结果发现场景级机会，由 opportunity critic 过滤，并在局部 guardrails 下只进化相关策略生成候选；随后进行 Pareto 引导的全局引擎集成，评估候选组合并维护跨轮 Pareto 可行档案；最后用历史 A/B 记录训练的评估器对档案排序，选出下一轮或线上测试配置。
**结果**：在四城市留出 replay 日志上，同预算下 DispatchEvolve 是唯一在每个城市全部 6 个目标均提升的方法，宏观平均可行提升 0.350%，最强基线 0.088%；15 次等效引擎评估后平均改善全部 6 目标，最强基线 30 次仅改善 5 个。生产 A/B 测试中，四城 CR/GMV 估计均为正，单城最高 CR +1.07%、GMV +1.32%、AR +0.97%，DCAA 降 3.09%。

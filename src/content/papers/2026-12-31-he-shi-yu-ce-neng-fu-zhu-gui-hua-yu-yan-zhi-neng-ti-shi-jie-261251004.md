---
title: When Does Prediction Help Planning? A Survey of World Models for Language Agents
title_zh: 何时预测能辅助规划？语言智能体世界模型综述
authors:
- Tusher Bhomik
- Soumik Bhattacharjee
affiliations:
- Department of Computer Science and Engineering, Bangladesh University of Engineering
  and Technology (BUET), Dhaka, Bangladesh
arxiv_id: '2612.51004'
url: https://arxiv.org/abs/2612.51004
pdf_url: https://arxiv.org/pdf/2612.51004
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 语言 Agent 世界模型评估与选型
tags:
- World Models
- Language Agents
- Model-Based Planning
- Predictive Fidelity
- Survey
- Model Selection
one_liner: 基于126项研究量化世界模型预测保真度与下游性能的一致性，发现平均约75%一致但小差距下不可靠
practical_value: '- 在推荐/广告模拟器选型时，不应只拿环境预测准确率当唯一标准：需评估预测误差是否实际改变了 Agent 后续策略（例如是否导致不同的
  query 改写或商品选择）；若变化不影响最终排序结果，高保真模拟器可能收益有限。

  - 当不同世界模型或用户模拟器的预测指标差距小于 10 个百分点时，用预测精度选型几乎不可靠（一致率仅 57%），业务上应结合离线仿真或 A/B 测试决策。

  - 可借鉴干预实验思路：对世界模型注入典型预测误差，观察智能体动作分布是否改变，从而识别哪些预测错误是“决策相关”的，再针对性优化模拟器。

  - 报告评估时要同时提供预测指标与下游业务指标的对应关系，避免仅报告模拟器 MSE/Accuracy 却不说策略收益。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

## 动机
语言智能体常用世界模型预测动作后果、做规划与策略学习，但用预测保真度来选择模型是否可靠一直缺少系统证据。

## 方法关键点
- 分类 126 项语言智能体世界模型研究，覆盖构建方式、使用方式和应用领域。
- 从 41 项研究中提取 1,431 对预测指标与下游性能的比较；剔除包含作者自身方法偏差的配对后，计算预测保真度与下游结果的一致率。
- 另对 14 项含至少三个变体的研究进行分析，比较“按最佳预测分数选中最佳下游性能”的命中率与随机选择的差异。

## 关键结果
- 在 26 项研究的非绑定比较中，平均 75% 的情况下预测保真度与下游性能指向同一变体（95% CI: 66-84%）。
- 按指标组合平均后一致率降至 70%；当预测差距低于 10 个百分点时，一致率仅 57%（95% CI: 45-69%）。
- 在 14 项多变体研究中，选择预测分数最高变体命中最佳下游性能的概率为 46%，随机选择为 26%。
- 结论指出：模型选择应关注哪些预测错误会改变智能体动作，以及这些变化如何影响下游性能，而非只看预测精度。

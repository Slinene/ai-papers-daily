---
title: Closed-Loop Post-Training of Flow-Matching Policies for Autonomous Driving
title_zh: 自动驾驶 Flow-Matching 策略的闭环后训练
authors:
- Yuxiao Chen
- Maximilian Igl
- Peter Karkus
- Alexander Naumann
- Jef Packer
- Bertrand Douillard
- Michael Watson
- Lan Feng
- Boris Ivanovic
- Marco Pavone
affiliations:
- NVIDIA
- EPFL
- Stanford University
arxiv_id: '2612.29249'
url: https://arxiv.org/abs/2612.29249
pdf_url: https://arxiv.org/pdf/2612.29249
published: '2026-12-17'
collected: '2026-12-18'
category: Training
direction: 闭环后训练 · 自蒸馏策略优化
tags:
- Closed-loop training
- Flow Matching
- Self-Distillation
- Policy Gradient
- Autonomous Driving
- Post-training
one_liner: 提出闭环自蒸馏训练方法，用奖励或专家修正策略自身轨迹，以不到 3% 训练算力将自动驾驶策略事故间隔提升 2.6 倍
practical_value: '- 在线闭环后训练：推荐/对话 Agent 部署后会产生分布偏移，用低成本在线样本（用户反馈、规则检查）对生成式策略做少量后训练，不必全量
  BC 重训，R-CSD 只用了 <3% 算力即可显著提升性能。

  - 自蒸馏 + 修正目标：生成推荐/query 后，用规则（如价格/库存/合规）或奖励模型检查失败样本，修复或重定向失败结果后作为蒸馏目标，避免人工标注，让模型从自身错误中学习。

  - Flow-GRPO 证明 Flow-Matching/diffusion 策略头可以稳定使用 policy gradient；对生成式推荐中采用 Semantic
  ID 或离散 token 的扩散模型，GRPO 可成为 RLHF 之外的策略优化选择。

  - 工程上：模型无关的闭环训练基建支持高吞吐在线采样与梯度更新，是 Agent/推荐在线学习平台的核心组件；先搭建采样-评估-修复-蒸馏链路，再逐步迭代策略。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

动机：端到端驾驶策略主要靠行为克隆（BC）训练，但策略自驾驶时小错误会进入演示数据未覆盖的状态，误差逐步累积。闭环训练能解决这种分布偏移，但缺乏高吞吐基础设施，且 Flow-Matching（FM）动作头的训练配方复杂，因此实际应用很少。

方法关键点：
- 构建模型无关的闭环训练基础设施，支持后训练大型 VLA 自动驾驶策略所需的高吞吐。
- 验证 FM 策略可以通过 Flow-GRPO（策略梯度）和 CL-SFT（闭环监督微调）进行有效后训练。
- 提出 Corrected Self-Distillation（CSD）：Expert CSD 从专家演示构造目标；Reward CSD 用定制奖励检查策略自身规划，结合场景几何和记录的未来轨迹，修复或重定向失败规划后蒸馏回策略。

关键结果：在 AlpaSim 模拟器中，R-CSD 将强基座策略 Alpamayo 2 Edge 的每次事故平均行驶距离提升 2.6 倍，停车标志场景成功率提升 6 倍，且额外算力仅为 BC SFT 的 2.6%（约 243 H100 GPU-hours vs 9500）。

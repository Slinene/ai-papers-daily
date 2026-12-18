---
title: 'REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling'
title_zh: REINFORCE-K：用 KL 正则化重要性采样实现稳定异步强化学习
authors:
- Jian Hu
- Yifan Zhang
- Binfeng Xu
- Hao Zhang
- Linglin Jing
- Shaokun Zhang
- Yunheng Zou
- Huiying Li
- Jan Kautz
- Yi Dong
affiliations:
- NVIDIA
arxiv_id: '2612.27713'
url: https://arxiv.org/abs/2612.27713
pdf_url: https://arxiv.org/pdf/2612.27713
published: '2026-12-16'
collected: '2026-12-18'
category: Training
direction: 异步强化学习稳定性优化
tags:
- Asynchronous RL
- Importance Sampling
- KL Regularization
- LLM
- Tool-calling Agents
- MoE
one_liner: 保留未裁剪 IS 并加 KL 惩罚，稳定异步 RL 训练，无需 kernel 工程
practical_value: '- 在异步在线学习/持续训练系统中，面对 rollout 与 learner 的策略滞后，不要简单依赖 mask 或 clipping
  丢弃样本；可保留未裁剪 IS，并加入 KL(π_learner || π_rollout) 惩罚，无偏且能控制方差，适合搜索/推荐策略快速迭代。

  - 对 LLM 生成式推荐或 Agent 工具调用，若需异步 rollout 提升吞吐，不必投入大量工程做 TII 式的 kernel 对齐，直接在损失中加 KL
  正则即可稳定训练，显著降低工程门槛。

  - 注意 KL 方向：惩罚应加在 learner 侧，使当前策略靠近行为策略；落地时通过监控 importance weights 方差和 KL 值调整正则系数，避免训练初期波动。

  - 对于 MoE 大模型和长轨迹任务，该方法比 sample mask 更鲁棒，可作为异步 RL 训练 baseline 组件，尤其适用于线上闭环学习场景。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：异步 RL 让 LLM 在 rollout 生成时继续学习，但 rollout engine 与 learner 因 weight lag 和 kernel mismatch 导致重要性采样（IS）不稳定；常用 mask/clipping 牺牲精度，TII 需要 kernel 工程且未解决 weight lag。

方法关键点：REINFORCE-K 保留未裁剪的 IS，额外加一个 KL 惩罚项，使 learner 概率分布靠近 rollout engine 记录的概率。理论证明，在比值有界时，该惩罚限制 importance weights 的方差，同时每个 token 的奖励更新保持无偏。

结果：在真实软件环境长程工具调用 Agent 任务上，35B MoE 模型取得最佳 held-out 结果；在 9B dense 模型上保持训练而 sample mask 崩溃；在推理任务对照中，无需 kernel 工程，训练稳定性与准确率达到带 TII 的 IS 水平，且在大 policy lag 下依然稳定。

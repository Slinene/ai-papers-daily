---
title: 'Beyond Bitwise Consistency: Sparse Activation Replay for Heterogeneous LLM
  Training'
title_zh: 超越比特级一致性：异构 LLM 训练的稀疏激活重放
authors:
- Yan Bai
- Lingrui Mei
- Simiao Zhang
affiliations:
- NVIDIA
- University of Chinese Academy of Sciences
arxiv_id: '2612.44577'
url: https://arxiv.org/abs/2612.44577
pdf_url: https://arxiv.org/pdf/2612.44577
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: 异构 LLM 强化学习的激活重放优化
tags:
- Sparse Activation Replay
- Straight-Through Estimation
- Heterogeneous RLHF
- Gradient Fidelity
- Anchor Placement
- INT8 Activation
one_liner: 提出 Sparse A-STE，用稀疏 activation anchors 与 straight-through estimation 在异构训练中复用
  sampler 状态，显著降低梯度误差
practical_value: '- 在电商/广告/搜索推荐场景做 RLHF 或生成式策略训练时，若 sampler 与 trainer 使用不同硬件、精度或 kernel，仅对齐
  token 概率或 router indices 仍可能产生明显梯度偏差；可考虑传输少量关键层激活作为 anchors，并用 STE 在前向替换、反向传递梯度。

  - anchor 放置比数量更重要：固定通信预算下，均匀间隔 anchors（balancing block length）比集中在 terminal 附近更利于降低梯度误差；如果目标只是逼近
  dense replay 的梯度，优先选择均匀布局。

  - 压缩激活传 anchor 时，用 Hadamard 旋转 + INT8（Had-INT8）可以抑制 outlier 对量化 scale 的影响，5 个 INT8
  anchors 的通信成本低于 3 个 BF16 状态，适合带宽受限的异构训练链路。

  - 梯度保真度并不完全等同于在线策略质量：sparse anchors 可大幅提高梯度近似度，但在线训练中不同布局的最终策略准确率可能反转；实际系统应同时监控梯度误差与目标
  horizon 上的策略指标，避免仅凭离线梯度诊断做决策。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

**动机**：LLM 强化学习通常由 sampler 生成 response，trainer 并行打分。即便两者对每个 token 的概率估计完全一致，由于 kernel、精度或计算图不同，相同的输出梯度经不同中间状态传播，仍会产生不同的 policy gradient。这种梯度偏差在 INT3/FP8 rollout + BF16 training 等异构场景尤其严重，直接影响策略优化。

**方法关键点**：
- 提出 Sparse Activation Replay with Straight-Through Estimation (Sparse A-STE)：将 decoder 分成若干 blocks，sampler 在选定层输出处发送 anchors；trainer 前向用 sampler 的 anchor 值，反向传播通过自身 block 做 STE，将 incoming derivative 不变地传给本地输出。
- anchors 采用 Hadamard-rotated INT8 (Had-INT8) 压缩：每组 128 channels 先做 Walsh-Hadamard 变换，再量化，5 个 anchors 每 token 仅 10.16KiB，低于 3 个 BF16 状态。
- anchors 同时充当 checkpoints，支持 1F+1B 单前向块反向传播，省去一次 decoder forward。
- 固定 terminal anchor 时，移动前面 anchors 不改变 loss 但改变 Jacobian 与梯度；均匀间隔 minimizes 最大 block 长度，降低误差上界。

**关键实验**：
- 在 Qwen3-30B-A3B-Base 的 34 个 mixed-reward DAPO 问题上，固定 layer-40 terminal，4 个均匀间隔 anchors 将 mean policy-gradient error 从 10.78% 降至 1.79%（相对 dense replay），且全部 34 问一致降低。
- 跨七种 decoder，spacing 在 28 个比较中均降低 mean query-gradient error，相对 route replay 降低 30.2–88.7%。
- INT3 rollouts 在线 DAPO 训练：step 60 时，spaced anchors 相对 TIS+R3 提升 screened accuracy 8.47pp，clustered 提升 12.50pp；spacing 在 step40 领先但 step60 被反超，说明梯度保真度不完全预测在线策略质量。

**最值得记住的一句话**：相同 loss 甚至相同 logits 不代表相同梯度；均匀间隔的 activation anchors 在固定通信预算下能显著降低梯度误差，但在线训练中选择 layout 必须按目标 horizon 评估最终策略。

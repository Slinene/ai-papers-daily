---
title: 'Value-Flow DPO: Single-Stage Preference Optimization Provably Equivalent to
  RLHF'
title_zh: Value-Flow DPO：可证明等价于RLHF的单阶段偏好优化
authors:
- Tian Xu
- Bohan Yang
- Chenyang Wang
- Runze Wang
- Zhiheng Yao
- Yi-Chen Li
- Pengyuan Wang
- Yang Yu
affiliations:
- 南京大学
arxiv_id: '2612.34066'
url: https://arxiv.org/abs/2612.34066
pdf_url: https://arxiv.org/pdf/2612.34066
published: '2026-12-21'
collected: '2026-12-22'
category: Training
direction: 偏好优化 · 单阶段RLHF等价
tags:
- DPO
- RLHF
- preference optimization
- Bellman constraint
- on-policy learning
- KL regularization
one_liner: 补上被DPO推导丢弃的reward有界约束，用Bellman/TD惩罚实现等价RLHF的单阶段对齐
practical_value: '- 在生成式推荐/广告文案生成中，如果要对商品标题、推荐理由或push文案做偏好对齐，可以直接用类似 TD penalty 隐式执行
  KL 正则 RL：把 decoder logits 当作 Q 值，在 on-policy rollout 上约束 Q(s,a) − β log π_ref(a|s)
  − V(s'') 的范围，既能学到点击偏好，又不用单独训练 reward model，适合单阶段线上更新。

  - 对物品 token 序列生成（如 Semantic ID 路径生成）或搜索 query 改写，可借鉴 value flow 机制：让当前 token 的 Q
  值吸收后继状态价值和参考策略 log 概率，使偏好信号传播到离线数据未覆盖的状态，缓解生成结果偏离 SFT 策略、出现冷门但低质商品的问题。

  - 如果业务已采用 DPO 微调生成式推荐模型，注意 DPO 可能让输出分布漂移过大、遗忘通用能力；可加一个基于参考模型 log 概率的 Bellman/TD
  正则项，或直接限制 implicit reward 范围，控制 KL divergence，降低 alignment tax。

  - 工程实现上，可将 on-policy rollout 与当前 preference mini-batch 共用 prompt 以降低额外采样成本；TD 目标中的
  V 函数务必加 stop-gradient，否则训练不稳定；α 和 β 需要联合调节，β 控制 KL 强度，α 控制 Bellman 约束强度。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

**动机**  
DPO 把 RLHF 的两阶段压缩成单阶段，但实验上缺少 on-policy 学习、参考正则化弱，出现 squeezing effect 和通用能力遗忘；理论上 DPO 与 RLHF 不等价的根因一直不清楚。

**方法关键点**  
- 重新审视 DPO 的 MDP 推导：从 reward 到 Q 函数的 change of variables 丢失了 reward 有界约束，导致 implicit reward 可以趋向 ±∞，破坏与 RLHF 的等价性。
- 提出 VfDPO：在 DPO 目标上恢复 reward 有界性，形式化为 Bellman 约束 Q(s,a) − β log π_ref(a|s) − V_Q(s') ∈ [Rmin, Rmax]。
- 实用化：用 TD penalty 在 on-policy rollout 上执行该约束，目标为偏好损失 + α·E[ Q_θ − β log π_ref − SG(V_Qθ) ]²；stop-gradient 用于稳定训练。
- 价值流机制：TD 目标把后继状态的 Q 值和参考 log 概率传播到当前 Q 值，完成动态规划式 KL 正则 RL，同时获得 on-policy 学习与参考锚定。
- 理论保证：VfDPO 等价于 RLHF，且继承 KL 散度上界 D_KL(π_VfDPO, π_ref) ≤ H(Rmax−Rmin)/β。

**关键实验**  
在 Llama-3.2-3B-Instruct 和 Qwen2.5-7B-Instruct 上，用 UltraFeedback 偏好数据训练，对比 DPO、IPO、SimPO、ORPO 以及 PPO、GRPO。结果：AlpacaEval 2 LC 胜率在 3B 模型上提升 3.72 点（15.1%），在 7B 模型上提升 7.13 点（17.3%）；Arena-Hard SC 提升 6.3 点（13.1%）。训练中 KL 散度：DPO 峰值超过 300，VfDPO 稳定在约 125。七项通用能力基准平均分：DPO 较 SFT 下降 3.76，VfDPO 提升 0.27，基本消除 alignment tax；同时明显缓解 chosen/rejected log-probability 同时下降的 squeezing effect。

**最值得记住的一句话**  
DPO 与 RLHF 不等价的根因是 change of variables 丢失了 reward 有界约束；把该约束写回 Q 空间成为 Bellman 约束，单阶段训练也能获得 RLHF 的 on-policy 学习与 KL 正则效果。

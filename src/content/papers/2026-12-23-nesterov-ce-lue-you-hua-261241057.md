---
title: Nesterov Policy Optimization
title_zh: Nesterov 策略优化
authors:
- Yuzhong Zhao
- Lingjie Jiang
- Yilin Jia
- Xun Wu
- Daixuan Cheng
- Tengchao Lv
- Zhiliang Peng
- Shaohan Huang
- Li Dong
- Lei Cui
affiliations:
- Microsoft Research
arxiv_id: '2612.41057'
url: https://arxiv.org/abs/2612.41057
pdf_url: https://arxiv.org/pdf/2612.41057
published: '2026-12-23'
collected: '2026-12-25'
category: Training
direction: 离线 RL 训练 · 策略锚点正则
tags:
- RLVR
- Policy Mirror Descent
- Nesterov anchor
- off-policy RL
- LLM post-training
- forgetting
one_liner: 用 Nesterov 移动锚点与无重要性采样的策略镜像下降，在异步离线 RL 中同时稳定任务提升与通用能力保持。
practical_value: '- 生成式推荐/搜索 query 生成/Agent 决策用 RL 微调时，若采用异步 rollout 与训练分离，GRPO/PPO
  的 importance ratio 会因策略陈旧和训练/推理量化不一致而失效；可直接换成 NPO 的 ratio-free 损失：对行为策略中心化的 log-ratio
  做奖励协方差 + 方差惩罚，避免 IS 方差。

  - 持续训练/多任务在线学习可复用 Nesterov 锚点：维护参数 EMA（β=0.99），再与当前参数插值（α=0.90）作为 KL 正则参考；它比冻结初始模型更允许任务进步，比仅锚定上一步更能抑制漂移，适合电商推荐模型的滚动更新，防止灾难性遗忘。

  - 评估 LLM 策略上线时，业务指标之外要区分“真实遗忘”和“输出温度锐化”：用全局温度校准后的 PPL（ΔPPL*）监控通用能力，避免把 logit 缩放误判为退化；NPO
  的 PMD 方差项天然抑制 logit scale 膨胀，可作为正则选型依据。

  - 工程实现上可参考其异步训练设置：量化 rollout 模拟训练/推理 mismatch，同步权重每 32 步，行为分布记录 top-128 + tail 桶以节约存储；若部署
  FP8/FP4 推理与训练不一致，应先评估 ratio-free 目标或锚点策略。'
score: 8
source: huggingface-daily
depth: full_pdf
---

真实 LLM post-training 普遍是异步离线：rollout 来自旧策略，且训练/推理栈不一致（如 FP4 量化），这使 GRPO/SC 等 on-policy 假设失效，任务 accuracy 崩溃，通用文本 PPL 显著漂移。单纯冻结锚点又限制任务上限。

**方法关键点**
- NPO 将 Policy Mirror Descent 与 Nesterov 更新锚点结合：每步最大化 advantage 并惩罚与锚点 π_φ 的 KL。
- 通过最小化 PMD 最优性条件的残差方差，导出 ratio-free 损失：对行为策略 μ 中心化的 log-ratio h_θ 做 -Â·h_θ + 1/2 E_μ[h_θ^2]，其中奖励项用组中心奖励，方差项在行为分布上解析计算。
- 锚点更新 m_{k+1}=βm_k+(1-β)θ_{k+1}，φ_{k+1}=αθ_{k+1}+(1-α)m_{k+1}；β 控制慢平均记忆长度，α 控制 lookahead 拉回强度，二者解耦长期记忆与近端约束。
- 工程上行为分布用 top-128 + tail 桶记录，锚点参数 FP32 维护。

**关键结果**
Qwen3.6-35B-A3B 异步 FP4 训练，NPO 在 Countdown Pass@1 83.98%（最强 baseline GSPO 68.16%），AIME 24-26 平均 Pass@1 51.67%（TIS-SC 48.33%），多环境 Agentic RL 平均成功率 85.81%（BPO 63.15%），且 ΔPPL 保持在 -0.05 到 +0.04。所有 baseline 都在峰值后塌缩或退化。

**最值得记住的一句话**
移动锚点（慢平均 + lookahead）配合无重要性采样的 PMD 目标，是实现高奖励、低遗忘 LLM 离线 RL 的简单原则路径。

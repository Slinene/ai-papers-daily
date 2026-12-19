---
title: 'A Fusion of Minds: Multi-Teacher On-Policy Distillation across Dynamic Depth'
title_zh: 多教师在线策略蒸馏：跨动态深度的专家融合
authors:
- Runyang You
- Zhiyuan Liu
- Juntao Cheng
- Tiezheng Yu
- Yongqi Li
- Wenjie Li
affiliations:
- The Hong Kong Polytechnic University
- Sichuan University
- Shanghai Jiao Tong University
- Huawei Technologies Ltd.
arxiv_id: '2612.28238'
url: https://arxiv.org/abs/2612.28238
pdf_url: https://arxiv.org/pdf/2612.28238
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: 多教师在线蒸馏 · 动态深度选择
tags:
- MOPD
- On-Policy Distillation
- Intermediate Supervision
- Dynamic Depth Selection
- LLM
- Knowledge Distillation
one_liner: 提出Depth-MOPD，在中间层融合多教师预测并动态选择高损失层，恢复约90%基模型到专家差距，省39.7%算力
practical_value: '- 多领域模型合并（如电商多品类推荐、搜索多意图模型）时，不要只在最终输出层做蒸馏；用原生 LM head 读出中间层预测进行蒸馏，能捕获更多专长（论文显示中间层
  divergence 是输出层的 2-9 倍）。

  - 动态深度选择：用每层蒸馏损失的 EMA 做在线调度，同时保留一个探索槽给最少访问层，可以在固定算力预算下比全深度监督提升约 4.6 个百分点并省 39.7%
  训练算力。这个思想可迁移到推荐模型的多任务/多专家中间特征蒸馏。

  - 教师融合权重：基于 base-relative alignment（教师相对 base 的偏移 vs 教师相对学生的偏移的加权余弦）动态决定各专家贡献，比固定路由或单一教师更能实现互补融合；多个垂直领域模型合并时可借鉴，无需预设领域标签。

  - 工程上，用 student 的 top-K 候选集和流式 log-sum-exp 避免全词表概率张量，可在多教师中间层蒸馏时减少显存占用。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**
RL 训练出的领域专家（数学、编码、指令遵循）各自专长主要体现于中间层的 next-token 预测变化，输出层分布只是表面。输出层蒸馏（MOPD）后，teacher–student 差距在中间层仍然很大，且不同 backbones/domains 的差距深度不同、收敛速度不同。因此只对齐最终输出会浪费专家的中间表征能力。

**方法关键点**
- **中间层预测蒸馏**：在 student 自身生成轨迹上，用原生 LM head 读出选定中间层的 next-token log-probabilities，与教师逐 token 比较。
- **多教师融合**：在每个 layer/token，利用 base-relative alignment 计算每个专家的融合权重。定义两个 shift：教师相对 base 的 shift `s_m = z_Tm - z_B`，教师相对 student 的 shift `d_m = z_Tm - z_S`；用 student 的 top-K 候选分布 `q` 加权，计算 `s_m` 和 `d_m` 的 centered cosine，取正部，归一化后作为权重 `w_m`。融合目标为 `sum(w_m * z_Tm)`。
- **动态深度选择**：维护每一层的蒸馏损失 EMA 和访问计数。每步选择 `k` 个中间层，其中 1 个分配给最少访问层（探索），其余 `k-1` 个选 EMA 最高的层（利用）。选择完全基于在线训练损失，无需额外诊断。
- **训练目标**：输出层 loss + 所选中间层 loss 的平均值。中间层使用 detached score-function surrogate，避免全词表梯度爆炸。

**关键实验与结果**
在两个模型家族、三个规模（DeepSeek-R1-Distill-Qwen-1.5B/7B, SmolLM3-3B）上训练一个统一学生，整合数学、编码、指令遵循三个专家。训练数据来自 DAPO-Math-17k、DeepCoder-Preview、Rubrics-To-Tokens。评估用 AIME24/25、AIMO、LiveCodeBench v5、CodeContests、CodeElo、IFEval、IFBench。
- Depth-MOPD 整体恢复率分别达到 91.79%（1.5B）、88.94%（3B）、89.86%（7B），约恢复 90% 的 base-to-specialist 差距。
- 相对输出层路由 baseline MOPD-Router，整体恢复率提升 8.2-14.5 个百分点。在所有 baseline（MOPD, MOPD-Router, Open-MOPD, Latent-MOPD）中，Depth-MOPD 均排名第一。
- 动态深度选择比全深度监督提升 4.60 个百分点，同时训练 GPU 小时减少 39.7%。
- 中间层融合呈现更均衡的多专家混合（有效专家数 Neff≈1.7-1.9），而输出层更集中（Neff≈1.5）；早期层共享均衡混合，深层出现领域特化。

**最值得记住的一句话**：能力整合不应等到最终输出；在中间层动态融合多专家的预测，能更高效地实现多领域专家到单模型的统一。

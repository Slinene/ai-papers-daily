---
title: Polyphase Looped Language Models
title_zh: 多相位循环语言模型
authors:
- Zekun Wang
- Shijie Geng
- Huiyuan Chen
- Chuanneng Sun
- Zekai Wang
- Yingqiang Ge
affiliations:
- Georgia Institute of Technology
- Rutgers University
- Case Western Reserve University
- Massachusetts Institute of Technology
arxiv_id: '2612.39608'
url: https://arxiv.org/abs/2612.39608
pdf_url: https://arxiv.org/pdf/2612.39608
published: '2026-12-23'
collected: '2026-12-24'
category: LLM
direction: 循环语言模型的潜在状态分布估计
tags:
- Looped Language Models
- Latent Variable Models
- Sinusoidal Embedding
- Efficient Sampling
- Reasoning
- LLM Architecture
one_liner: 用相位正弦嵌入在循环状态邻域并行计算多个状态并平均预测，以估计潜在状态分布
practical_value: '- 可将循环 Transformer block 作为用户/上下文潜在状态推断模块，在生成式推荐中替代深度堆叠，降低参数同时保留推理深度。

  - 借鉴 polyphase 思路：对同一 latent state 用不同 phase 生成多个 next-item/next-query 分布并取平均，可提升推荐多样性和校准性，类似轻量集成。

  - 训练时直接优化平均 next-token 分布，端到端稳定无需额外正则或收敛约束，工程实现简单，适合迁移到在线学习或增量训练场景。

  - 用于 Agent 推理链路时，可在一次前向中并行模拟多个推理假设，降低采样成本，适合需要快速权衡多假设的搜索推荐决策场景。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：语言模型可视为潜在变量模型，从上下文推断潜在状态并解码下一 token。循环语言模型用循环作为归纳偏置，让状态收敛后解码，但收敛结果只是点估计。人类倾向于在多种解释的分布上做判断，受此启发，作者希望估计潜在状态的分布。

方法关键点：直接采样潜在状态代价高，因为每个样本需要独立跑循环。Polyphase looped language model 用 phase 的正弦嵌入参数化循环达到的状态邻域，在一次前向中并行计算 K 个邻域状态；预测时取 K 个 next-token 分布的平均，训练时优化该平均分布的负对数似然。

关键结果：在 140M 到 1.3B 参数规模上，polyphase 模型比循环语言模型 Parcae 取得更低验证损失、更高 LAMBADA 准确率和 CORE 分数；训练稳定，无需 Parcae 依赖的额外技巧；达到 Parcae 最终损失所需训练 token 更少，生成速度更快。预训练后直接评估，ARC、HellaSwag、PIQA、BBH 在各尺寸均超过 Parcae；数学问题后训练后，在 GSM8K 和 MATH-500 上解决更多问题（370M 参数及以上）。

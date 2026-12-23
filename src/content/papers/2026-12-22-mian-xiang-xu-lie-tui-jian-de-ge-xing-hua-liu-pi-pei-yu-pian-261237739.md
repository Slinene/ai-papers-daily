---
title: Personalized Flow Matching with Dual Preference Dynamics for Sequential Recommendation
title_zh: 面向序列推荐的个性化流匹配与双重偏好动态
authors:
- Chengkai Liu
- Jianling Wang
- Kai Yin
- Lingfeng Shi
- James Caverlee
affiliations:
- Texas A&M University
arxiv_id: '2612.37739'
url: https://arxiv.org/abs/2612.37739
pdf_url: https://arxiv.org/pdf/2612.37739
published: '2026-12-22'
collected: '2026-12-23'
category: GenRec
direction: 生成式推荐 · 双流偏好动态
tags:
- Flow Matching
- Sequential Recommendation
- Generative Recommendation
- Personalized Prior
- Dual Preference Dynamics
one_liner: 提出PMFlow，用历史个性化先验初始化生成，并以全局偏好流与即时兴趣流分别建模长期与短期偏好
practical_value: '- 生成式推荐可以用用户历史表示作为个性化先验初始化生成过程，而不是从纯噪声开始；在电商 next-item 生成中，可直接复用已有序列编码器的输出作为
  latent 起点，既缩短推理步数又保留个性化，在线 serving 时能降低 latency。

  - 将长期偏好与短期兴趣拆成两条流分别建模，在电商场景值得尝试：长期流捕捉品牌/品类忠诚，即时流捕捉促销、节气、会话内行为；推理时根据 query 类型或 session
  新鲜度加权融合，能更好平衡复购与发现。

  - 若业务中要引入生成式推荐，flow matching 比 diffusion 训练更稳定、采样步骤更少，工程上可以与双流结构结合；先通过个性化先验缩小候选空间，再用双流生成/打分，可减少在线生成成本。

  - 评估应同时对比判别式排序模型和生成式基线（diffusion、flow variants），才能确认生成式推荐的相对收益；业务实验中不要只看生成模型之间的比较，也要看是否真正超过现有排序模型。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：生成式序列推荐把 next-item 预测视为将概率分布传输到目标 item，表达力优于判别式方法，但现有方法有两类问题：从随机噪声开始生成，丢弃用户历史上下文；单一生成流将长期稳定偏好与短期波动兴趣纠缠在一起，导致行为建模冲突。

方法关键点：PMFlow 采用 Personalized Prior 从用户历史中提取生成起点，缩短流轨迹并保留个性化；设计 Multi-Flow 架构：Global Preference Flow 负责长期口味，Instant Interest Flow 负责即时上下文驱动的转换；推理时融合两个流，平衡历史一致性与即时上下文。训练使用 flow matching 目标，避免扩散模型的多步采样开销。

结果：在 4 个基准数据集上，PMFlow 稳定超越当前最优判别式、diffusion-based 与 flow-based 基线。

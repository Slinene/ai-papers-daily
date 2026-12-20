---
title: Controlling Generative Sampling to Reduce Early-Horizon Regret in Bandits
title_zh: ARC-GO：控制生成采样以降低 Bandit 早期遗憾
authors:
- Ashutosh Soni
- Peizhong Ju
- Atilla Eryilmaz
- Ness B. Shroff
affiliations:
- The Ohio State University
- University of Kentucky
arxiv_id: '2612.28430'
url: https://arxiv.org/abs/2612.28430
pdf_url: https://arxiv.org/pdf/2612.28430
published: '2026-12-17'
collected: '2026-12-20'
category: GenRec
direction: 生成式 bandit · 自适应区域控制
tags:
- Bandits
- Generative Models
- Discrete Diffusion
- Flow Matching
- Regret Minimization
- Adaptive Region Control
one_liner: 提出自适应区域控制生成采样，在 large action bandit 中降低早期累计遗憾 13-45%
practical_value: '- 在生成式候选生成（电商商品组合、广告创意、搜索 query 推荐）上线时，不要无条件全局采样，可维护历史高奖励动作邻域作为受控生成区域，每轮让
  region 与 global 竞争；region 得分结合观测 reward 与 count-based allowance，容忍生成模型精度不足。

  - 对离散动作空间（商品 id、query 词表、slate 组合）可用 discrete flow matching / diffusion 作为生成器，并通过
  reward-weighted 共享模型在重叠区域间迁移，提高样本效率，适合冷启动/少样本场景。

  - 区域划分可基于 embedding 相似度或历史高奖励动作邻域，但需保留 fresh exploration 预算，避免区域坍缩，保证能发现新的高 reward
  区域。

  - 若有离线 bandit/warm-start 数据，可评估不同区域约束下的 early-horizon regret，预期比无条件生成器降低 13-45%
  的早期遗憾，说明减少无效曝光有实际收益。'
score: 7
source: arxiv-stat.ML
depth: abstract
---

**动机**：大规模离散动作空间（如推荐 slate、序列生成）无法在查询预算内枚举，生成模型虽能从少量已评估样本提出新动作，但全局无条件生成会浪费查询在低质量 proposal 上，导致早期遗憾高。

**方法关键点**：ARC-GO 在每轮决定“在哪里生成”。将动作空间划分为全局空间与围绕历史高奖励动作的局部区域，区域评分结合观测 reward 和 count-based allowance（用于容忍生成模型不完美）；共享 reward-weighted 模型在重叠区域间学习，fresh exploration 维持发现新区域能力。底层生成器基于 discrete flow matching / discrete diffusion 实现，可直接采样离散动作。

**关键结果**：在 LatentCode、MovieLens slates、TFBind8 的 warm-start 确定性 reward 模拟中，六组模型-基准对比里，ARC-GO 最终查询的平均累计 regret 比对应无条件生成器降低 13–45%；分析验证了区域选择动态和 unseen action 提出频率，条件有限 horizon 分析给出局部 proposal 质量何时能补偿搜索空间限制。

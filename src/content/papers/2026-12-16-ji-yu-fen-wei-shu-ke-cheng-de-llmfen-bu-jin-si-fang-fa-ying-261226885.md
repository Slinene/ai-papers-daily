---
title: 'Climbing the Ladder: Quantile-based Curricula for the Distributional Approximation
  of LLMs under Rare Constraints'
title_zh: 基于分位数课程的LLM分布近似方法应对罕见约束
authors:
- Pedro Ferreira
- Thibaut Thonet
- Jos Rozen
- Marc Dymetman
affiliations:
- Institute for Logic, Language and Computation (ILLC), University of Amsterdam
- NAVER LABS Europe
- Independent Researcher
arxiv_id: '2612.26885'
url: https://arxiv.org/abs/2612.26885
pdf_url: https://arxiv.org/pdf/2612.26885
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: 约束生成 · 课程学习 · DPG
tags:
- Distributional Policy Gradient
- curriculum learning
- constrained generation
- LLM fine-tuning
- quantile
- energy-based model
one_liner: 提出分位数课程策略，逐步收紧约束，解决罕见约束下DPG无训练信号问题
practical_value: '- 当业务约束稀有（如广告文案必须包含特定卖点词、合规话术、敏感词规避）时，不要直接用 DPG 硬训，可设计连续 verifier，用分位数课程逐步收紧阈值，显著改善训练信号和生成多样性。

  - 两种变体按需选择：若 verifier 能给出连续分数且可解释阈值，用 DPG-Step-Threshold；若只想控制分数分布的尾部行为，DPG-Step-Moment
  的指数倾斜更平滑。

  - 与 prompting 相比，该方法可离线微调生成模型，保持分布多样性，适合批量生成推荐理由、搜索广告标题、个性化 push 文案；工程实现需注意采样和重要性权重开销，建议先在小规模数据验证。

  - 课程阶段间用上一阶段策略初始化并复用样本，避免策略漂移过大；该思路可迁移到 RLHF 中处理稀疏奖励，将二值奖励扩展为连续分数并设置课程。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：Distributional Policy Gradient (DPG) 通过重要性采样在自身样本上微调 LLM 以逼近能量模型目标，但当约束满足率极低时，有效样本稀少，训练信号几乎为零，模型无法向目标分布移动。

方法：将直接逼近最终目标改为课程式逼近。构造一系列中间目标，逐步从基础模型插值到最终目标；每个中间目标由 DPG 训练，并用上一阶段策略初始化。中间目标从当前策略样本的上分位数自适应确定：DPG-Step-Threshold 逐步提高 verifier 分数阈值；DPG-Step-Moment 用指数倾斜逐步加大分数矩权重。

结果：在词汇约束（基础满足率低至 10^-6）和分类器定义的个性化约束上，两种变体均避免 vanilla DPG 的模式坍塌和随机种子方差，且比 prompting 更接近目标分布。

---
title: Variance-Reduced Post-Training via Action-Level Behavior Policy Optimization
title_zh: 动作级行为策略优化实现方差缩减的后训练
authors:
- Jingkai Huang
- Berkin Cilingiroglu
- Tommaso Dreossi
- Qinxun Bai
- Zhengyuan Zhou
arxiv_id: '2612.40903'
url: https://arxiv.org/abs/2612.40903
pdf_url: https://arxiv.org/pdf/2612.40903
published: '2026-12-23'
collected: '2026-12-26'
category: Training
direction: 策略梯度方差缩减 · 行为策略优化
tags:
- variance reduction
- policy gradient
- importance sampling
- behavior policy
- post-training
one_liner: 提出 AL-BPO 框架，将行为策略作为动作级提议分布，最小化重要性采样策略梯度方差，提升样本效率
practical_value: '- 在推荐/广告的 RL 训练（如 contextual bandit、slate RL）中，若使用 importance sampling
  估计策略梯度，不要固定用当前策略采样；引入独立的 action-level proposal 分布，按动作的梯度贡献（score-weighted critic）加权采样，可显著降低梯度方差。

  - proposal 分布可参数化为轻量网络，用单步随机梯度更新，与 actor 更新交替进行；即使 critic 不精确，也能近似方差最优的采样策略，适合在线大规模训练。

  - 在 LLM post-training（RLHF / GRPO）和生成式推荐/Agent 调优中，可将 token 级生成时的采样分布视为 proposal
  而非当前 policy，通过优化 proposal 降低序列级梯度噪声，提高样本效率。

  - 保持状态分布 on-policy（轨迹仍由当前策略收集），仅调整动作采样，避免引入过大的 distribution shift；在推荐场景中相当于用当前策略探索用户上下文，但用方差更优的动作采样策略选择
  item/query。'
score: 7
source: arxiv-stat.ML
depth: abstract
---

**动机**：策略梯度方法方差高，导致样本效率低。现有方差缩减技术大多在固定采样策略下改进估计器，但默认的 on-policy 动作采样并非方差最优——按策略访问频率采样会系统性地欠采样高梯度贡献的动作。

**方法关键点**：提出 AL-BPO，在保持状态分布 on-policy 的前提下，将行为策略视为每个 on-policy 状态下的动作级提议分布。对 one-step importance-sampled 策略梯度估计器，方差被分解为不可约的状态项和可控的动作项，后者可通过 AL-BPO 闭式最小化。在精确 critic 与采样 oracle 下，只要 score-weighted critic 依赖动作，就能获得比 on-policy 采样严格更紧的非凸 SGD 收敛界。进一步扩展到近似 critic 和参数化行为策略的单步随机更新。

**关键结果**：理论证明 AL-BPO 提供了更紧的收敛界，经验验证显著提升策略梯度的样本效率。该方法被应用于 post-train Qwen3-4B-Instruct，结合 Arena Physica 的 EM 基础模型作为物理奖励验证器，完成 one-shot 射频天线设计。

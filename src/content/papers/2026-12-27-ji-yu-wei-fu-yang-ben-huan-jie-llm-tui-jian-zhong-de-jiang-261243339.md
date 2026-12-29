---
title: 'Mitigating Reward Hacking in LLM-based Recommendation: A Preference Optimization
  Approach'
title_zh: 基于伪负样本缓解 LLM 推荐中的奖励黑客
authors:
- Heyu Chen
- Junkang Wu
- Guoqing Hu
- Kexin Huang
- Xiang Wang
- Jiancan Wu
affiliations:
- University of Science and Technology of China
- Shanghai Key Laboratory of Data Science
arxiv_id: '2612.43339'
url: https://arxiv.org/abs/2612.43339
pdf_url: https://arxiv.org/pdf/2612.43339
published: '2026-12-27'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · 偏好优化 · Reward Hacking
tags:
- LLM4Rec
- Reward Hacking
- Preference Optimization
- DPO
- Pseudo-negatives
- Sequential Recommendation
one_liner: 引入伪负样本作为锚点，减弱 LLM 推荐偏好优化中的梯度不敏感区域，抑制 reward hacking
practical_value: '- 在 LLM 推荐/生成式商品排序中用 DPO/SimPO 时，不要只看训练 reward margin 上涨：若 HR@1
  早停后回落，说明 reward hacking。可参考论文的 over-optimization 分析，用 D_KL(π_θ||π_ref) 横轴拟合 golden
  reward，监控峰值位置。

  - 直接复用 pseudo-negative 技巧：在偏好目标中额外加入一个虚拟负样本。SimPO 下固定其 reward=0，DPO 下用 -β log π_ref(positive|x)+β
  log Z(x) 构造。几乎零额外成本，却能显著改善未采样负样本的梯度传播，缓解 one-class 推荐数据下采样负样本覆盖不足的问题。

  - 多负样本偏好优化（如 S-DPO）虽有帮助，但计算成本高且不能根治 ε-insensitive region；电商大候选集场景优先尝试伪负样本，避免成倍采样负样本的推理/训练开销。

  - 该思路可迁移到 push/广告文案等隐式反馈生成推荐：若正样本真实、负样本靠采样，伪负样本可作为稳定对比基线，让优化信号越过采样负样本影响全局排序。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：LLM 推荐普遍用偏好优化（DPO/SimPO）对齐用户偏好，但训练时 reward margin 持续增大、推理时 HitRatio 却早停后下降——这是 reward hacking。推荐数据是一类反馈，负样本靠采样，导致未采样负样本几乎得不到梯度更新，优化只分离正样本和少量采样负样本，全局排序不变。论文从梯度视角将这一现象形式化为「ε-insensitive region」：pairwise 更新对未采样负样本的排序影响趋近于零，且该区域在 Bradley-Terry 模型下可占偏好空间相当大比例（如 ε=0.99 时面积达 63.8%）。

**方法关键点**：
- 理论分析：一般 pairwise 偏好模型下，p_ik 对 p_ij 的偏导数在 p_ik 接近 0 或 1 时趋于 0，说明优化采样对 (y_i, y_j) 无法改变未采样对 (y_i, y_k)。
- SIRIUS 框架：引入伪负样本 y_0（虚拟 item，不属于候选集），作为稳定锚点，使正样本与伪负样本的对比梯度能传播到未采样负样本，缩小 ε-insensitive region。
- 伪负样本 reward 构造：DPO 下设置 r_0 = -β log π_ref(y_i|x)+β log Z(x_u)；SimPO 下直接设 r_0=0，参考自由且全局有界。
- 训练时负样本集从 {y_j} 扩展为 {y_j, y_0}，新增损失项几乎无额外计算开销。

**关键实验**：在 LastFM、Goodreads、Steam 三个公开数据集上，以 LLaMA-2-7B 为 backbone，对比 GRU4Rec、SASRec、ChatRec、TALLRec、LLaRA、DPO、SimPO、S-DPO 等。结果显示 SimPO w/o LN + SIRIUS 取得最优：LastFM HitRatio@1 0.7315（相对 DPO 提升 14.42%），Goodreads 0.7857（相对 DPO 提升 21.59%），Steam 0.8550（相对 DPO 提升 16.29%）。过优化曲线显示 SIRIUS 延迟了 golden reward 峰值，证实其能减轻 reward hacking。

**最值得记住的一句话**：推荐场景下偏好优化的核心瓶颈不是 margin 不够，而是未采样负样本掉进 ε-insensitive region 导致梯度不传播；伪负样本锚点能以极低成本改善这一问题。

---
title: 'Alignment Modulo Prompt Baselines: Learning Best-of-$k$ Selection from One
  Reward Bit'
title_zh: 对齐模提示基线：从单比特奖励学习 Best-of-k 选择
authors:
- Xiaoyu Li
- Lanxin Zhao
- Dai Shi
- Jiaojiao Jiang
- Junbin Gao
- Andi Han
affiliations:
- University of New South Wales
- University of Sydney
- University of Cambridge
arxiv_id: '2612.26595'
url: https://arxiv.org/abs/2612.26595
pdf_url: https://arxiv.org/pdf/2612.26595
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 对齐 · Best-of-k 选择
tags:
- Best-of-k
- Preference Learning
- Sample Compression
- Copeland Tournament
- LLM Alignment
- Single-bit Feedback
one_liner: 证明单比特奖励日志下可学习 Best-of-k 选择器，达到最优样本复杂度并抑制大k过优化
practical_value: '- 利用二元反馈构造成对偏好：在仅有曝光/点击等弱反馈时，可将用户行为样本与参考策略随机采样样本配对，训练比较器，避免估计绝对分数或通过阈值。

  - 使用 partial-class sample compression 正则化：训练比较器时，通过样本压缩抑制对噪声 tie 样本的过拟合，提升泛化能力。

  - truncated Copeland tournament 聚合 top-k 选择：在候选集较大时，采用锦标赛方式聚合成对比较结果，限制活跃候选数量（k0
  ≤ k），降低大 k 带来的过优化风险。

  - 无需显式 prompt 基线：生成式推荐中，为每个 query 生成多个候选后，可直接用比较器选择最佳，避免估计 prompt 难度偏移。'
score: 6
source: arxiv-stat.ML
depth: abstract
---

**动机**：Best-of-k 推理时选择仅依赖同一 prompt 下响应的相对质量，不受 prompt 特定分数偏移影响。实际后训练日志常只有单响应和单二元奖励比特，能否用单响应反馈学习选择器，无需估计 prompt 基线？

**方法关键点**：当二元奖励类的 alignment dimension d 有限且冻结参考策略 π_ref 可查询时，可学习选择器。将有标签响应与 π_ref 的无标签采样配对，随机化呈现顺序，构造比较：奖励不同时比较识别更好者；奖励相同时表现为公平硬币（无 tie 指示）。隐藏 ties 导致样本复杂度从两个有标签响应的 O(d/ε) 跃升到单比特日志的 Θ(d/ε^2)，无约束 ERM 可能过拟合 tie coins。通过 partial-class sample compression 达到最优 Θ(d/ε^2) 比较速率；并使用 round-robin Copeland tournament 截断到活跃 slate cap k0 ≤ k，将比较准确度传递给 Best-of-k 选择，抑制大 k 过优化。

**结果**：合成任务与 Qwen2.5-3B/7B-Instruct 生成响应实验验证了方法，达到最优样本复杂度并有效控制大 k 过优化。

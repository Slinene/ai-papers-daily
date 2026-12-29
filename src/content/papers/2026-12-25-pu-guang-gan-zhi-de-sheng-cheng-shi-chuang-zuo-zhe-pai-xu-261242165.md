---
title: Exposure-Aware Generative Creator Ranking
title_zh: 曝光感知的生成式创作者排序
authors:
- Niloufar Naeeni
- Shayan Alipour
- Mehdi Kargar
- Morteza Zihayat
affiliations:
- Toronto Metropolitan University
arxiv_id: '2612.42165'
url: https://arxiv.org/abs/2612.42165
pdf_url: https://arxiv.org/pdf/2612.42165
published: '2026-12-25'
collected: '2026-12-29'
category: GenRec
direction: 生成式排序 · 曝光公平
tags:
- Generative Ranking
- Exposure Fairness
- LLM
- KL Regularization
- Creator Recommendation
- Distribution Shaping
one_liner: 提出 REDS 框架，用 KL 正则化曝光分布，让生成式排序同时提升相关性与曝光公平性
practical_value: '- 在生成式排序模型的训练损失中加入 KL 正则化项，将目标曝光分布（如按历史曝光分桶的先验）注入输出概率，可有效控制列表中的曝光分配，缓解热门偏差，适合电商长尾商品推荐。

  - 采用分组曝光目标：将候选按曝光水平分桶（头部/腰部/尾部），分别约束组级和个体级曝光目标，比仅约束整体分布更细粒度，能精确调节不同曝光群体的可见度。

  - 推理阶段可对生成 logits 施加曝光偏置或温度调整，实时塑造候选列表的多样性，无需重训练即可在线上动态平衡相关性和公平性。

  - 对 Agent 生成推荐 Query 或候选列表的场景，可将曝光公平作为约束加入 prompt 或奖励函数，引导 LLM 生成更均衡的推荐结果。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：LLM 生成式排序直接输出有序创作者标识符，但标准 next-token prediction 只最大化下一 token 似然，对列表级曝光分配缺乏控制。在创作者平台，这会放大头部创作者的可见度，加剧曝光集中和反馈循环。

**方法关键点**：提出 REDS 框架，对项目局部的创作者分布进行曝光感知的分布整形。核心是用 KL 散度目标将模型输出的创作者分布拉向预设的 visibility-aware 曝光目标，其中目标分为组级（如按历史曝光分桶）和创作者个体级两个粒度。通过正则化生成概率，使排序列表在保持相关性的同时，按照预设的曝光结构分配可见度。

**关键结果**：在两个创作者排行榜数据集上，REDS 提高了排序相关性，将曝光向不太可见但相关的创作者转移，并降低了创作者群体及个体层面的可见性集中度（Gini/集中度指标下降）。

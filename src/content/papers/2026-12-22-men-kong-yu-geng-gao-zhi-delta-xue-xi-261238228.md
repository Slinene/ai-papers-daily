---
title: Gated and Higher-Rank Delta Learning
title_zh: 门控与更高秩 Delta 学习
authors:
- Steve Ta
- Yifan Zhang
- Shuzhen Li
- Jianyi Zhang
- Hossein Valavi
affiliations:
- Princeton University
arxiv_id: '2612.38228'
url: https://arxiv.org/abs/2612.38228
pdf_url: https://arxiv.org/pdf/2612.38228
published: '2026-12-22'
collected: '2026-12-24'
category: Training
direction: 深度学习优化 · Delta 学习
tags:
- Delta Learning
- Gated Delta Learning
- Higher-Rank Update
- Ridge Regression
- Training Dynamics
- Interpretability
one_liner: 将 Delta 学习扩展为带门控和更高秩联合修正的加权岭回归形式，并系统分析低能量方向的作用
practical_value: '- 在线增量更新推荐模型时，可借鉴 GDL 的 ridge 缩放：对隐藏状态乘 γ=1-ηλ 相当于对残差流做阻尼，限制新样本对旧知识的覆盖，缓解
  CTR/CVR 小时级更新中的灾难性遗忘。

  - DDL-2/GDL-2 对最近 r 个预测做联合低秩修正，适合多任务推荐共享底层：维护滑动窗口的多任务预测误差并做低秩校正，而不是只修当前任务，可减少任务间梯度冲突。

  - 低能量方向承载 95%+ 修正能量，但只保留 top 奇异分量会升 loss，说明 LoRA 等低秩适配 rank 不能过低，且初始化/门控权重需要按任务搜索；等权初始化
  vs 偏向当前 key 的初始化在不同任务上效果不同，值得做超参调优。

  - 门控降低写入六层后的保留比例，但跳过源层对后续更新影响相似，表明层间存在冗余补偿；在蒸馏/剪枝大模型时，可用门控识别即便输出衰减仍影响后续计算的层，避免直接跳过。'
score: 6
source: huggingface-daily
depth: abstract
---

DDL 的局限在于：相邻层的 key 正交时，过时的预测不会被修正；key 重叠时，新修正又会扰动旧预测。

本文从统一的加权岭回归目标出发做两个扩展。GDL 在 DDL 目标上增加 ridge 惩罚，等效于对每个子层的输入状态整体乘以缩放因子 γ_l = 1 - η_l λ_l，从而为残差流提供门控。DDL-2 将单步 key-value 修正推广为联合修正最近 r 个预测，更新秩不超过 r；GDL-2 则同时包含门控与更高秩联合修正。对得到的更新规则，作者推导了下降条件以及齐次算子的谱。

实验采用固定预训练预算。GDL-2 在 LAMBADA 上取得最低 perplexity，条件是学习到的窗口权重初始时偏向当前 key；若将这些权重初始化为相等，则在 BABILong QA1-QA5（带干扰项）上获得最高平均准确率。Rank-1 GDL 在 MQAR 和 StateBench 上领先。分析发现，训练后的模型依赖低能量方向：四个窗口检查点的前导奇异分量平均捕获 95.8%-98.7% 的修正能量，但仅保留该分量会提高每个测试窗口的 next-token loss，即使恢复原始范数也如此。门控会减少某个写入在六层后的保留比例，然而跳过源层对后续更新的改变量与有无门控相近，说明层的影响可以在写入衰减后继续存在。

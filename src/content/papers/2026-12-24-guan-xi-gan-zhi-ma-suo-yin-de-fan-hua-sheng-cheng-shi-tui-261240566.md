---
title: Generalizable Generative Recommendation with Relationship-Aware Code Indices
title_zh: 关系感知码索引的泛化生成式推荐
authors:
- Jujia Zhao
- Xinyu Lin
- Suzan Verberne
- Zhaochun Ren
affiliations:
- Leiden University
- National University of Singapore
arxiv_id: '2612.40566'
url: https://arxiv.org/abs/2612.40566
pdf_url: https://arxiv.org/pdf/2612.40566
published: '2026-12-24'
collected: '2026-12-25'
category: GenRec
direction: 生成式推荐 · Semantic ID 泛化
tags:
- Generative Recommendation
- Semantic ID
- Codebook Reindexing
- Neighborhood Supervision
- Adaptive Decoding
- Generalization
one_liner: 提出GenGR，通过几何引导重索引构造关系感知码索引，将码本邻域融入监督与解码，提升生成式推荐泛化性
practical_value: '- 码本重索引是低成本增强：对学习到的码本按嵌入空间近邻排序（近似TSP），使索引距离直接反映语义/协同相似度，后续邻域操作只需索引加减，无需存储pairwise相似度或重复计算嵌入距离。可轻松应用于已有Semantic
  ID推荐系统。

  - 邻域监督泛化trick：训练时在one-hot目标上叠加一个基于索引距离的三角形分布（半径r、混合权重λ），让模型从相关码学习，尤其对冷启动/unseen
  item transition有帮助。注意r和λ需要调，太大或权重大会损害性能，建议从r=2~4, λ=0.03~0.05开始。

  - 自适应邻域解码：在beam search前根据预测熵动态扩散概率，不确定时扩散更强，可显著提升Hit/NDCG而不增加beam宽度，推理时间几乎不变（实验显示beam
  20达到beam 40/80的性能，时间减半/四分之一）。适合线上低延迟场景。

  - 评估时关注unseen transition子集：推荐系统泛化性通常用整体指标掩盖，可以额外构造训练中未出现的相邻item对测试子集，能更直接衡量模型是否真正利用码级关系泛化，这对于电商场景中新组合的曝光很重要。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

动机：生成式推荐以语义ID（SID）生成下一物品，但标准训练用one-hot监督，解码时beam search只看当前码概率，忽视了码本内码嵌入之间的局部邻近关系。这种局部关系编码了码级别的语义/协同相似性，若能利用，可促进相关码之间的信息共享，提高泛化能力，特别是在未见过的item transition上。

方法关键点：
- 几何引导重索引：对每个码本独立排序，最小化连续码嵌入的总欧氏距离（近似TSP），使新索引距离可作为嵌入邻近度的轻量代理。由此，邻域可通过索引差快速确定，无需存相似度矩阵。
- 邻域监督：训练时构造基于索引距离的三角形分布，与one-hot混合（混合权重λ，半径r），将监督信号扩散到邻近码，同时保持精确码为主目标。
- 自适应邻域解码：推理时在beam expansion前，用高斯核将每个码的概率在邻域内扩散，扩散强度β由归一化预测熵决定（不确定时更强），并使用log概率增量更新分数以保持每个beam前缀的总分数质量不变。

关键结果：
- 在Games、MicroLens-50K、Instrument三个公开数据集上，GenGR在Hit@5/10、NDCG@5/10全部12个指标上排名第一。例如Games Hit@10: 0.02985 vs 最强基线EAGER 0.02695；MicroLens-50K Hit@10: 0.03017 vs 最强基线HSTU 0.02692；Instrument NDCG@10: 0.01323 vs 最强基线ReSID 0.01160。
- 在专门的unseen transition子集上，GenGR在三个数据集NDCG@10分别达到0.01010、0.01095、0.01029，均显著高于对比的生成式基线（如LETTER、ReSID等）。
- 消融表明三个组件均有贡献：随机码顺序、取消邻域监督、取消概率扩散都会降低性能。效率上，重索引一次<0.85秒，训练时间几乎不变，解码beam 20时间与普通beam 20相当（20.21ms vs 21.04ms），但性能可媲美beam 80（时间仅1/4）。

一句话记住：通过重新组织码索引使局部邻近关系显式化，并在监督和解码中利用码级邻域，是提升生成式推荐泛化性的轻量而有效途径。

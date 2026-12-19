---
title: 'CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social
  Coordination'
title_zh: CrowdDirector：基于稀疏社交协调的可控多人体运动生成
authors:
- Yiming Huang
- Wojciech Zielonka
- Siwei Zhang
- Alexander Richard
- Michael Zollhöfer
- Lingjie Liu
affiliations:
- University of Pennsylvania
- Meta
arxiv_id: '2612.29413'
url: https://arxiv.org/abs/2612.29413
pdf_url: https://arxiv.org/pdf/2612.29413
published: '2026-12-17'
collected: '2026-12-19'
category: Other
direction: 多人体运动生成 · 层级扩散
tags:
- Multi-Human Motion
- Diffusion Transformer
- Social Coordination
- Hierarchical Generation
- Controllable Generation
- Motion Forecasting
one_liner: 层级生成框架分离全局社交协调与局部全身运动，在多人运动生成、预测和关系控制上达到 SOTA 并支持大规模人群
practical_value: '- 层级解耦思想可迁移到多实体序列生成：先联合生成低维关键表征（如用户意图、物品类别、交互关系），再独立解码高维具体行为，避免直接联合生成高维序列导致复杂度随实体数爆炸。

  - 交替时间/社交注意力适合处理多实体时序数据：在用户行为序列或会话推荐中，可交替使用时间自注意力与实体间交叉注意力，显式建模实体关系，同时控制计算开销。

  - 共享解码器 + 全局条件 latent：共享 BodyDiT 独立生成每个个体，并结合 SocialDiT 提取的全局上下文 latent，可类比为推荐系统中共享底层模型、用全局上下文（如场景、活动、人群特征）条件控制每个用户/会话的生成，提升扩展性和一致性。

  - 显式关系命令注入注意力实现可控生成：将 proximity、gaze、relative orientation 等关系约束融入注意力，可借鉴为在生成式推荐或广告文案生成中加入显式业务规则（价格区间、类目搭配、用户关系）到注意力层，实现可控输出。'
score: 6
source: arxiv-cs.CV
depth: abstract
---

动机：多人运动生成需要同时建模个体行为与群体级社交协调。现有方法要么成对组合交互，限制全局协调；要么联合生成所有人体全身运动，复杂度随人数增长而急剧增加。关键洞察是：社交协调可以在一个紧凑、具有社交表达力的运动空间中联合建模，无需联合合成每个人的全身运动。

方法关键点：CrowdDirector 采用层级生成框架，将全局社交协调与局部身体运动分离。第一阶段 SocialDiT 是一个社交扩散 Transformer，交替使用时间注意力和社交注意力，联合生成所有人的根节点、头部和手腕轨迹，捕捉空间关系和粗粒度身体活动。它支持个体描述和场景描述作为语义引导，并将 proximity、gaze、relative orientation 等关系命令融入社交注意力，实现显式群体控制。第二阶段从 SocialDiT 提取上下文社交 latent，补充显式轨迹，结合共享的 BodyDiT 运动先验，为每个人独立生成富有表现力的全身运动。

关键结果：在 Embody3D 数据集上，CrowdDirector 在文本到运动生成、运动预测和关系控制三个任务上达到 state-of-the-art；模型能够泛化到超出训练分布的人群规模，在单张 NVIDIA A100 上以 24.4 FPS 生成 32 人场景。

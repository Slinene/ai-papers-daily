---
title: 'Orbit: State Tracking with Orthogonal and Triangular State-Space Models'
title_zh: Orbit：正交与三角状态空间模型的状态跟踪
authors:
- Dennis Rochau
affiliations:
- Institute of Mathematics, Technische Universität Berlin
arxiv_id: '2612.47027'
url: https://arxiv.org/abs/2612.47027
pdf_url: https://arxiv.org/pdf/2612.47027
published: '2026-12-29'
collected: '2026-12-30'
category: Other
direction: 状态空间模型 · 状态跟踪表达性
tags:
- state-space models
- orthogonal matrices
- state tracking
- group theory
- language modeling
- Mamba
one_liner: 提出 Orbit 层，以正交旋转块与三角耦合提升状态跟踪表达性和语言建模性能
practical_value: '- 长期用户行为序列建模：Orbit 的正交旋转块参数化能保证状态转移稳定，适合用 SSM 替代 Transformer 处理超长
  session 行为序列，降低显存和计算；可借鉴 block-wise decay 和 gate 平衡记忆与遗忘。

  - 状态跟踪能力：电商购物车、优惠券叠加、订单状态机等本质上类似群/半群状态跟踪，Orbit-T 的双层三角结构对需要绝对状态（世界坐标）的任务更准确，可在召回/排序模型中引入结构化状态模块。

  - 工程选择：Mamba-3 的 MIMO lift、commuting blocks 和逐块衰减是提升表达性的有效技巧；业务中序列模型容量有限时，优先验证这些轻量改进，而非直接引入非交换块。

  - 简单结构优先：论文显示无 MIMO lift 时非交换块不带来 loss 下降，提示业务落地应避免盲目复杂化，从正交/交换结构逐步增加复杂度，先验证收益。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：状态跟踪任务要求模型随着 token 更新隐藏状态，如置换、自动机、机器人姿态；现有线性递归 SSM（Mamba、DeltaNet）表达能力有限，需从群论角度明确什么结构能精确跟踪群元素乘积。

方法关键点：用群论证明连续 d 层线性递归层能判定某有限群，当且仅当该群有长度 d 的子群链，其连续陪集作用是给定块尺寸正交矩阵群的商；均匀衰减不增加表达能力；可同时三角化（如 Mamba-3 的交换块）只能处理可解群。针对刚体运动，带写入的精确跟踪最小三角层数：动坐标系起点为 1，世界坐标系位置为 2。据此提出 Orbit 层：Orbit-O 为单层旋转块，Orbit-T 为两层耦合三角结构。训练无衰减时，单层在最小旋转块尺寸上解决 A5 和 S5；只有 Orbit-T 在世界坐标系位置任务上准确。

关键结果：在 250M 和 500M 参数语言模型上，Orbit-O 结合交换块、逐块衰减、门控和 Mamba-3 的 MIMO lift 取得最低测试 loss，分别比 Mamba-3 MIMO 低 0.0071 和 0.0018 nats，显著优于 Gated DeltaNet-2；若无 MIMO lift，非交换块没有降低 loss。

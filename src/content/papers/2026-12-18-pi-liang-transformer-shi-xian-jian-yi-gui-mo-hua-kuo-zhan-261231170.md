---
title: Easy Scaling with Batched Transformers
title_zh: 批量 Transformer 实现简易规模化扩展
authors:
- Yuhang Zhou
- Jianyu Wang
- Xiangjun Fan
- Chong Wang
affiliations:
- Meta AI
arxiv_id: '2612.31170'
url: https://arxiv.org/abs/2612.31170
pdf_url: https://arxiv.org/pdf/2612.31170
published: '2026-12-18'
collected: '2026-12-21'
category: Training
direction: 多 lane 架构与 scaling law 预测
tags:
- batched transformers
- scaling law
- LLM training
- forecasting
- Sinkhorn mixing
one_liner: 提出多 lane 独立权重并混合残差的 batched transformer，用 2-lane 切片以 2.4% 算力预测 4.5B 最终损失，误差
  1.3 milli-nats
practical_value: '- 在大规模模型（如电商搜索/推荐大模型）训练前，可借鉴两轴 scaling law：固定 lane 形状，只用 2-lane
  切片训练少量 tokens 即可预测全量模型最终损失，避免训练多个小模型 ladder 的高成本；前提是需要历史同架构模型若干对做校准。

  - 学习率可跨 lane 数迁移：同一 recipe 下，peak LR 随 lane 数按 n^{-0.32} 缩放（或直接用 recipe 规则 n^{-0.3}），可在小
  slice 上调好学习率再迁移到大模型，显著降低大模型调参成本。

  - 用 one-lane rehearsal 跟踪大模型训练的 loss spikes 和稳定性：按相同 token 序列和小 schedule 训练一 lane
  模型，可预测大模型训练后期的 loss 曲线、早期发现异常，作为监控与停机规则的一部分。

  - 架构层面：多 lane 独立权重 + 每个 sublayer 后 Sinkhorn 双重随机混合，在 matched tokens 下 loss 比 dense
  低 3–7 mCE，但 GPU 时间较慢；若吞吐是关键指标，需注意类似 track parallelism 的工程优化。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

**动机**
大模型训练前通常需要训练一个从小到大的模型阶梯，拟合 scaling law 并外推，计算昂贵且外推不可靠。期望一种架构能让扩展预测更简单、更准确。

**方法关键点**
- Batched transformer (BT-n)：n 个窄 transformer lane，各自拥有独立权重；共享词表 embedding；每个 attention/FFN 子层后用 learned doubly stochastic matrix M=Sinkhorn(Z) 混合残差流；输出头读取 lane 均值。
- 匹配 dense 参数：保持 depth 和 residual width，将 heads 与 FFN 单元划分到各 lane，使非 embedding 参数与 dense 基线相同。
- Slice：减少 lane 数但保留 lane 形状（宽度、深度、每 lane 结构），用于预测和 rehearsal。
- 两轴 scaling law：L(N,n)=E+AN^{-α}+BN^{-δ}n^{-β}，沿 lane size 和 lane count 预测损失。
- 学习率迁移：peak LR 随 lane 数 n^{-0.32} 缩放（与 recipe 规则一致），小 slice 调参可迁移到全模型。
- 预测协议：BT-2 切片校准 loss ratio，预测 BT-16 损失；BT-1 rehearsal 训练监控稳定性。

**关键实验**
- 数据 ClimbMix，模型 76M–4.5B non-embedding parameters，每个规模配对 dense 与 BT-16。
- BT-16 在 matched tokens 下比 dense 低 3.1–7.6 mCE，折算等于节省 2.8–4.9% 训练计算量。
- lane law 对 held-out 171M lane 误差 2.6 mCE，283M lane 误差 1.9 mCE。
- 预注册测试：4.5B BT-16 实际 loss 2.0898；BT-2 切片用 2.4% target compute（+14% 校准）预测 2.0885，误差 +1.3 mCE，68% band ±10.7；对比 dense scaling law 误差 13.0 mCE。
- 监控：90–98% 的 loss spikes 与 BT-1 rehearsal 一步内对应，健康运行无误报。

**最值得记住的一句话**
通过将 lane 数作为第二缩放轴并利用 slice，可以大幅减少大规模训练前的预测成本，但需接受 GPU 利用率较低的现实。

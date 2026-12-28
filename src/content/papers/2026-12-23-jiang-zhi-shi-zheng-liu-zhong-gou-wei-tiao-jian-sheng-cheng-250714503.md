---
title: Knowledge Distillation as Conditional Generation
title_zh: 将知识蒸馏重构为条件生成
authors:
- Jiequan Cui
- Beier Zhu
- Qingshan Xu
- Pengguang Chen
- Bei Yu
- Hanwang Zhang
- Richang Hong
affiliations:
- HFUT
- USTC
- SmartMore
- CUHK
- NTU
arxiv_id: '2507.14503'
url: https://arxiv.org/abs/2507.14503
pdf_url: https://arxiv.org/pdf/2507.14503
published: '2026-12-23'
collected: '2026-12-28'
category: Training
direction: 知识蒸馏 · 条件生成训练
tags:
- Knowledge Distillation
- Conditional Generation
- Split Tokenization
- Distribution Contraction
- Representation Learning
one_liner: 用条件生成建模教师表示分布，SplitTok 与 Distribution Contraction 实现新 SOTA
practical_value: '- 推荐/广告模型蒸馏常对 teacher/student logits 做 KL 或 embedding MSE，可改为条件生成建模
  teacher 表示分布，吸收预测不确定性，适合召回双塔、排序多任务 student 压缩。

  - SplitTok 把高维表示拆成多 token 再生成，可迁移到蒸馏高维 user/item embedding，避免大向量直接回归不稳定，也便于接入序列化存储或
  KV cache。

  - Distribution Contraction 用收缩 teacher 表示分布引入 label 监督，可替代额外分类辅助 loss，减少多任务调参；在电商
  CTR/CVR 半监督或无标注蒸馏场景有复用价值。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：传统 KD 只做 teacher/student 表示或预测的配对匹配，忽略 teacher 知识在 student 表示空间中的条件不可预测性。CondKD 将 KD 视为条件生成问题，建模 p(teacher repr | student repr)，以刻画迁移中的条件不确定性。

**方法**：直接条件生成有两个难点：高维优化与缺少标签语义监督。提出 SplitTok，把教师表示拆分为多个 token，稳定完成无监督 KD；进一步提出 Distribution Contraction，把标签监督嵌入条件重建过程，并给出理论分析，说明其作为多任务学习的稳定梯度代理，避免对多步采样表示显式加分类 loss。整体目标简化，减少超参调优，易于扩展到长 schedule。

**结果**：无监督 KD 在 CC3M 上比 KL baseline 提升 16.29%；有监督下 ResNet-50 on ImageNet 600 epochs 无额外数据达到 82.36% top-1，成为新 SOTA。

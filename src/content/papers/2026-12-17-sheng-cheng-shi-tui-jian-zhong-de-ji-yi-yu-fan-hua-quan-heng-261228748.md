---
title: Generalize or Remember? Rethinking Generative Recommendation from a Data-Centric
  Perspective
title_zh: 生成式推荐中的记忆与泛化权衡：数据驱动的On-Policy自蒸馏框架
authors:
- Yu Wang
- Yonghui Yang
- Le Wu
- Pengyang Shao
- Yunshan Ma
- Richang Hong
affiliations:
- Hefei University of Technology
- National University of Singapore
- Singapore Management University
arxiv_id: '2612.28748'
url: https://arxiv.org/abs/2612.28748
pdf_url: https://arxiv.org/pdf/2612.28748
published: '2026-12-17'
collected: '2026-12-18'
category: GenRec
direction: 生成式推荐 · 记忆-泛化权衡与On-Policy蒸馏
tags:
- Generative Recommendation
- Semantic ID
- Knowledge Distillation
- On-policy Distillation
- Memory Generalization Trade-off
- Sequential Recommendation
one_liner: 按跨用户转移是否重复划分记忆/泛化样本，用记忆教师仅在记忆样本上做on-policy SID蒸馏
practical_value: '- **按跨用户重复转移切分训练样本**：在电商序列推荐中，可把“最后交互商品→目标商品”的转移是否在其他用户历史中出现作为 memory
  标签，识别高频搭配/复购/关联购买。对这类样本单独建模或蒸馏，比全量统一训练更能抓 recurring patterns。

  - **同架构记忆教师 + 选择性蒸馏**：训练一个只在 memory 子集上收敛的同架构教师，学生保留全量原始 GR loss，仅对 memory 样本加 KL
  蒸馏。这避免把教师在泛化样本上的弱偏好强加给学生，适合业务中既要提升高频场景又不想伤害长尾/新品的场景。

  - **用学生自己生成的 SID 轨迹做 on-policy 蒸馏**：固定 ground-truth 前缀蒸馏与推理分布不一致，容易因早期 token 错误导致后续漂移。可让学生采样完整
  SID 轨迹，教师在同一学生前缀上给 token 级 KL，工程上只需多一次教师前向，R=1 通常够用，post-training 成本低于初始 SFT。

  - **不增加推理开销、可即插即用**：MemOPSD 只改 post-training 阶段，推理仍用原始 backbone；在 TIGER/LETTER/CARE/LatentR3
  四个 GR backbone 上相对提升 1.39%–9.07%，可直接迁移到现有生成式推荐模型。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
生成式推荐（GR）基于 Semantic ID 的离散 token 共享，天然具备跨 item 的泛化能力。但推荐场景中大量存在跨用户重复的相邻转移（如 A→B 在多个用户序列中出现），仅靠泛化无法充分利用这类 recurring knowledge。论文将训练样本按“目标转移是否在其他用户训练历史中出现”划分为 memory 与 generalization 两类，发现单独在 memory 数据上训练的模型能提升 memory 子集表现，但损害 generalization 和整体性能；且两类样本的梯度经常冲突。这引出一个核心问题：生成式推荐何时该泛化、何时该记忆？

## 方法关键点
- **数据划分**：对每个实例，若其最后交互 item→目标 item 的转移出现在其他用户训练序列中，则标记为 memory，否则为 generalization。
- **选择性记忆专门化与迁移**：训练一个与 student 同架构的 memory-specialized teacher，只在 memory 数据上训练；student 保留全量数据的原始 GR 目标，仅对 memory 样本施加额外蒸馏，避免直接干扰 generalization 样本。
- **On-Policy SID Self-Distillation**：student 从当前 rollout policy 采样 R 条完整 SID 轨迹，frozen teacher 在这些 student 生成的前缀上计算 token 级 KL 蒸馏。相比固定 ground-truth 前缀 KD，能缩小训练-推理分布差距，缓解早期 token 错误传播。
- **联合优化**：总损失 = 原始 backbone loss（所有样本）+ λ × memory 样本上的蒸馏 loss；只有 student 参数更新，teacher 冻结。

## 关键结果
在 Amazon Reviews 2023 的 Office Products、Video Games、Industrial and Scientific 三个数据集上，以 TIGER、LETTER、CARE、LatentR3 四个 GR 模型为 backbone，MemOPSD 带来一致提升，相对增益 1.39%–9.07%。消融显示：去掉原始 GR loss 会使 NDCG@10 下降最多 8.37%；替换为 ground-truth 前缀 KD 可能低于原始 backbone，验证 on-policy 蒸馏的必要性。case study 中，一个 memory 实例的目标 item 排名从 TIGER 的 27 提升到 MemOPSD 的 1。

## 一句话总结
按跨用户重复转移划分数据，用记忆教师只在 memory 样本上做学生轨迹 on-policy 蒸馏，是生成式推荐中平衡记忆与泛化的有效且低成本方案。

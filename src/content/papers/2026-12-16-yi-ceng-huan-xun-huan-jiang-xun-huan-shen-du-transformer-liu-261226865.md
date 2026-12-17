---
title: 'Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward
  Students'
title_zh: 以层换循环：将循环深度 Transformer 蒸馏为前馈学生模型
authors:
- James O' Neill
- Fergal Reid
affiliations:
- Fin AI Research
arxiv_id: '2612.26865'
url: https://arxiv.org/abs/2612.26865
pdf_url: https://arxiv.org/pdf/2612.26865
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: 循环深度 Transformer 蒸馏为前馈模型
tags:
- recurrent-depth transformers
- distillation
- LoRA
- feed-forward
- inference latency
- model compression
one_liner: 将循环深度 Transformer 展开为多个独立块并蒸馏成前馈模型，以少量权重内存换取推理延迟降低
practical_value: '- 若线上 LLM 使用循环深度架构（或 ReAct 风格多轮共享 block）导致推理延迟高，可考虑将循环步骤展开为独立层并蒸馏成前馈模型，用少量参数（如
  rank-32 adapter）换取单次前向推理，无需每圈重复计算。

  - 蒸馏时无需全量微调：为每个展开 block 加低秩 adapter，只在 gold-labeled 多选或少量蒸馏 token 上训练，然后以 0.7 尺度合并进原权重，工程实现轻量，适合快速迭代。

  - 当教师模型的每圈 update 衰减速率 ρ 可测时（如本文 Huginn ρ≈0.85），学生深度不需要随圈数线性增长，可据此选择最优展开层数，避免盲目堆叠；本文提供理论依据
  O(ρ^{2t})。

  - 对推荐/搜索中的大模型生成式候选或 Agent 多步推理，可尝试用教师模型的最终输出（无标签）蒸馏一个更浅的前向学生，12 步学生能匹配 32 步教师，减少线上服务延迟。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：循环深度 Transformer（如 Ouro、Huginn）通过重复使用同一个 block 增加深度而不增加参数，但推理时每个循环都需要完整前向传播，导致高延迟。本文探索相反权衡：把循环展开为多个不共享权重的 block，训练成普通前馈模型，用权重内存换取推理速度。

**方法关键点**：将教师模型 t 圈展开为 t 个独立 block；每个 block 加一个 rank-32 adapter，在 gold-labeled 多选数据上训练拟合教师全循环行为，随后以 0.7 尺度合并回原权重。当展开不能直接复现教师（如 Ouro 超过一圈）时，先用几十亿 token 蒸馏教师。理论分析表明：若教师每圈更新以速率 ρ 收缩（Huginn ρ≈0.85），则 t 圈输出与更大圈数输出的差异为 O(ρ^{2t}) nats/token，所以学生所需深度不随替换圈数增长。

**关键结果**：在十任务上，Ouro-1.4B 学生 24/48 层在相同层评估次数下分别超过教师 11.1 和 3.3 分；72 层学生匹配教师三圈和四圈表现。Huginn-3.5B 学生在六个多选任务上超过同循环次数教师 6.7–10.5 分；仅用教师 32 步输出无标签训练，12 步学生可匹配教师 32 步。代价是权重内存：Ouro 需 t 份 block，Huginn 参数增加不到 5%。增益在多选任务最明显，生成推理上 72 层学生落后三圈教师 3.5 分。

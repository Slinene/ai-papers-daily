---
title: 'SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual
  Learning'
title_zh: SP-LoRA：功能子空间分解的稳定-可塑 LoRA 持续学习
authors:
- Junkang Liu
- Fanhua Shang
- Jin Liu
- Hongying Liu
affiliations:
- College of Intelligence and Computing, Tianjin University
- School of Cyber Engineering, Xidian University
- Medical College, Tianjin University
arxiv_id: '2612.26269'
url: https://arxiv.org/abs/2612.26269
pdf_url: https://arxiv.org/pdf/2612.26269
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: LoRA 持续学习的子空间分配
tags:
- LoRA
- Continual Learning
- Subspace Decomposition
- PEFT
- Stability-Plasticity
one_liner: 将 LoRA 适应分解为稳定子空间与可塑子空间，通过功能子空间分配平衡持续学习的稳定性与可塑性
practical_value: '- 在推荐模型做增量/持续训练时，不要把所有 LoRA 更新隔离开，而是显式划分“稳定子空间”承载跨任务可迁移知识（如用户长期兴趣、商品通用表征）和“可塑子空间”捕捉任务/场景特定变化（如大促、新品类）。这能缓解灾难性遗忘，同时保持快速适应。

  - subspace-aware gradient learning 提示：对两个子空间采用不同梯度约束，例如稳定子空间使用较小学习率或约束更新幅度，可塑子空间更自由。可以在多域推荐或冷启动场景中用类似双通道
  LoRA 结构。

  - feature-aware merging 可用于合并多个 LoRA 专家或增量训练后的 adapter，降低特征漂移。在多任务推荐模型（如 MMoE+LoRA）中，合并共享与任务特定
  adapter 时注意对齐特征分布，而非直接权重平均。

  - 当用 LoRA 微调 LLM 做推荐或指令跟随时，可以使用子空间分解避免新任务覆盖旧能力，特别适合需要持续吸收新数据但又要保持旧领域性能的线上系统。'
score: 6
source: arxiv-stat.ML
depth: abstract
---

**动机**：持续学习需要在适应新任务与保留旧知识间平衡。现有 LoRA 基持续学习方法普遍采用隔离范式，将任务更新分开以减少干扰，但这忽略了 LoRA 更新方向的功能角色：共享子空间可能编码对未来任务有益的可迁移知识，而完全隔离则可能限制适应容量。稳定性-可塑性困境本质上是子空间分配问题。

**方法**：SP-LoRA 从特征子空间投影角度重新审视 LoRA，提出将 LoRA 适应分解为两个互补部分：稳定子空间用于累积可迁移知识，残差可塑子空间用于发现任务特定变化。通过显式控制 LoRA 投影空间的功能角色，并采用子空间感知的梯度学习优化对应更新；同时引入 feature-aware merging 策略整合已学更新，缓解表示漂移。

**结果**：在多个持续学习基准上，SP-LoRA 优于现有基于 PEFT 的 CL 方法，验证了功能子空间分解在平衡稳定性与可塑性上的有效性。

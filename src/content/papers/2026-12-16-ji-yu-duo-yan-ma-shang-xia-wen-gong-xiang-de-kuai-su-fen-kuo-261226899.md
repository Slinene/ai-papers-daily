---
title: Fast Block Diffusion Training via Multi-Mask Context Sharing
title_zh: 基于多掩码上下文共享的快速分块扩散训练
authors:
- Tengyu Pan
- Weilin Zhao
- Yutao Sun
- Yanghao Li
- Jianyong Wang
- Xu Han
affiliations:
- Department of Computer Science and Technology, Tsinghua University
- Beijing National Research Center for Information Science and Technology
- Jiangsu Collaborative Innovation Center for Language Ability, Jiangsu Normal University
arxiv_id: '2612.26899'
url: https://arxiv.org/abs/2612.26899
pdf_url: https://arxiv.org/pdf/2612.26899
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: 分块扩散语言模型训练效率
tags:
- Block Diffusion
- Language Model
- Training Efficiency
- Sparse Attention
- Multi-Mask Training
- Pretraining
one_liner: 用多掩码共享干净上下文，将分块扩散语言模型训练计算利用率从约50%大幅提升
practical_value: '- 若在搜索/推荐中采用 diffusion LM 生成 query、文案或 Semantic ID，可直接使用 MMT：同一条文本采样
  K 个 mask pattern，在一次 forward 中共享干净上下文，减少 clean context 重复编码的浪费。

  - 工程实现上，通过稀疏 attention mask 隔离不同 masked segment、只允许其 attend 共享 clean context，可避免串扰并保持训练稳定性；这对实现多掩码并行训练是关键
  trick。

  - MMT 在 matched compute 下只用更少 unique 样本即可达到更好效果，说明训练信号多样性可以部分替代数据量；在受限数据/加速迭代场景可优先提升
  mask 多样性而非单纯扩大 unique 样本。

  - AR 到 diffusion 适配训练中，MMT 在 matched-step 下保持下游质量并提升效率，适合已有 AR LLM 适配成 block diffusion
  时复用。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：Block Diffusion Language Models 在推理阶段能并行去噪、高效解码，但训练时每个样本会复制成 clean context 和 masked copy，只有 masked 部分参与 loss，计算利用率仅约50%。

方法：提出 Multi-Mask Training (MMT)，对同一段干净文本生成 K 个不同 mask pattern，在单次前向里通过稀疏注意力同时处理。每个 masked segment 只 attend 共享的 clean context，segment 之间互相隔离，从而共享 clean context 的编码计算，显著降低冗余。

结果：预训练在 matched compute 下，尽管接触更少 unique 训练样本，MMT 取得更好性能；在 AR-to-Diffusion 适配的 matched-step 协议下，MMT 保持可比下游质量同时提升训练效率。这揭示了数据唯一性与训练效率之间的 trade-off：多样 mask 采样带来的丰富训练信号可补偿 unique 样本暴露减少。

---
title: 'ReAdam: Reformulating Adam for Low-bit Quantization'
title_zh: 重新参数化 Adam 实现低比特量化
authors:
- Darshan Prabhu
- Dan Jurafsky
- Preethi Jyothi
affiliations:
- Indian Institute of Technology Bombay
- Stanford University
arxiv_id: '2612.29311'
url: https://arxiv.org/abs/2612.29311
pdf_url: https://arxiv.org/pdf/2612.29311
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: 低比特优化器状态压缩
tags:
- Adam
- Quantization
- Memory-efficient Training
- Optimizer State Compression
- Low-bit Training
one_liner: 将 Adam 优化器状态重构为尺度与归一化量，使其更适合低比特量化，性能持平且内存再降 5.3%
practical_value: '- 在大规模推荐模型或 LLM 训练中，显存瓶颈常来自 Adam 的一阶/二阶矩。ReAdam 提供了一种与 AdamW 性能持平的量化替代方案，可直接替换优化器，释放显存用于增大
  batch size 或模型容量。

  - 其核心思想——将无界、离群值多的原始梯度统计量拆分为稳定的尺度与归一化更新量，对 embedding 表、通信压缩或梯度稀疏化等场景有借鉴意义：先做尺度分离再量化通常更稳定。

  - 开源实现基于 bitsandbytes，工程集成成本低，可作为推荐/搜索模型训练中低比特优化器的候选 baseline，快速验证显存收益与精度损失。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**：Adam 优化器需要存储每个参数的一阶/二阶矩，内存开销大。现有内存高效方法通常保留 Adam 原始状态表示，对一阶/二阶矩独立量化。但原始矩无界且存在离群值，导致量化困难，需要设计更复杂的量化方案。

**方法关键点**：ReAdam 重新参数化 Adam 优化器状态，将状态分解为两个新坐标：(i) 梯度尺度（scale），(ii) 与 Adam 有效更新直接对应的归一化量。作者证明二阶矩的平方根是特别有效的尺度选择。这种重构在数学上等价于 Adam，但新坐标比原始矩对压缩更友好，更易做低比特量化。

**关键结果**：在文本、语音和视觉多个 benchmark 上，ReAdam 与现有低比特优化器性能相当，同时进一步减少 5.3%（相对）的优化器状态内存占用。代码已开源。

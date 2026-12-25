---
title: 'Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop
  and Gate'
title_zh: Multivac-RSI：统一循环与门控实现通用递归自改进平台
authors:
- Guanxu Chen
- Qihao Lin
- Jingyi Yang
- Xiaoya Lu
- Xuhao Hu
- Bo Zhang
- Xia Hu
- Zhuan Shi
- Jing Shao
affiliations:
- Shanghai Artificial Intelligence Laboratory
- Shanghai Jiao Tong University
- Fudan University
arxiv_id: '2612.39353'
url: https://arxiv.org/abs/2612.39353
pdf_url: https://arxiv.org/pdf/2612.39353
published: '2026-12-22'
collected: '2026-12-25'
category: Agent
direction: Agent 递归自改进平台
tags:
- Recursive Self-Improvement
- Agent Infrastructure
- Evolutionary Algorithms
- Unified Gate
- Multimodal
- Heterogeneous Devices
one_liner: 统一循环与门控平台，支持动态重写进化算法并让 agent 迭代优化自身方法
practical_value: '- 借鉴 Unified Loop 与 Unified Gate 解耦优化算法与执行环境，将推荐策略、prompt 或模型权重作为可编辑对象，通过进化算法动态调整，无需重新部署整个系统。

  - 借鉴自相似递归嵌套，在推荐系统中实现粗粒度（如候选集生成）和细粒度（如排序模型微调）的多层优化循环，agent 可改进自身的优化策略。

  - Unified Gate 的权限、预算、隔离、审计机制可直接用于生产环境中的 Agent 工具调用，保证对商品库、广告系统等敏感操作的访问安全。

  - 平台支持多模态和异构设备，可以扩展推荐系统的评估维度，例如在文本、图像、视频推荐场景中统一评估生成质量。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：递归自改进（RSI）是让 agent 持续进化自身能力的关键，但现有实现缺乏统一抽象、难以组合不同进化算法，且无法安全地跨设备执行。

**方法关键点**：平台由 Unified Loop 和 Unified Gate 构成。Unified Loop 支持进化算法的灵活组合与动态重写，自相似递归嵌套使 agent 能够改进自身的优化方法；Unified Gate 提供对异构设备（CPU、GPU、KVM 桌面、容器、3D 模拟器）和运行环境的受控访问，通过权限、预算、隔离、审计保证安全执行。

**关键结果**：在文本、图像、视频、音频等多模态通道上，跨多种设备，覆盖科学发现、计算机使用、具身操作、网络优化等场景，展示了进化算法的实时自我调整和不同场景的无缝集成。平台验证了通用递归自改进的可行性与安全性。

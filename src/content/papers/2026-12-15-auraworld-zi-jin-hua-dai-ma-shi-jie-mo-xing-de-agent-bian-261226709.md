---
title: 'AuraWorld: An Agent Harness for Self-Evolving Code to World'
title_zh: AuraWorld：自进化代码世界模型的 Agent 编排框架
authors:
- Yaqi Zhao
- Zeyue Tian
- Lin Wang
- Mingzhe Zheng
- Mengtian Li
- Weijia Chen
- Ziyu Wan
- Qifeng Chen
- Hongyu Liu
affiliations:
- The Hong Kong University of Science and Technology
- Noiz AI
- Shanghai Film Academy, Shanghai University
arxiv_id: '2612.26709'
url: https://arxiv.org/abs/2612.26709
pdf_url: https://arxiv.org/pdf/2612.26709
published: '2026-12-15'
collected: '2026-12-17'
category: Agent
direction: Agent 自进化世界模型与生成
tags:
- Agent
- World Model
- Video Diffusion
- Self-Evolving
- Code Generation
- Training Data Curation
one_liner: 提出 AuraWorld，让编码 Agent 通过自生成代理视频、审查修复与迭代训练专属渲染器，使代码世界逐步逼近想象画面
practical_value: '- 借鉴闭环数据迭代：将生成模型输出交给 Agent 审查、修复，再用于训练轻量适配器，适合电商商品视频生成、创意素材自动生产等场景，可降低人工标注成本并持续提升生成质量。

  - 用轻量 world-specific adapter（类似 LoRA/per-item adapter）按世界/商品/品类微调扩散模型，避免全量训练，适合多
  SKU 或多场景的生成式推荐与内容生成。

  - 基于诊断弱点的课程式任务生成（curriculum / hard example mining）可迁移到推荐模型训练：根据当前模型薄弱样本动态构造训练 batch
  或进行主动学习。

  - 以可执行代码定义世界/场景/任务，可作为 Agent 仿真环境，用于评估 Agent 在复杂交互中的规划与执行能力，对构建虚拟购物助手、电商导购 Agent
  的评测环境有启发。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：代码驱动世界模型中，编码 Agent 编写可执行程序，其粗粒度 proxy videos 引导视频扩散模型生成逼真画面；但作为世界创作者，Agent 应持续观察、修正并提升真实度与一致性，现有方法缺乏让 Agent 参与迭代优化的闭环。

方法关键点：AuraWorld 提出 Agent harness，将 Agent 置于世界创建中心，为每个世界优化专属渲染器（renderer），使渲染器适配 Agent 的想象。流程从单张参考图出发，Agent 构建可执行世界并验证任务代理（task proxies），然后多轮训练轻量世界特定适配器（adapter）。每轮中，当前渲染器生成 proxy–video 对，Agent 审查并修复以筛选训练数据；根据每轮诊断出的弱点，设置更具挑战性的任务，逐步提升 renderer 在控制保真度、世界一致性和整体质量上的表现。

关键结果：大量评测显示 AuraWorld 在控制保真度、世界一致性、整体质量上持续超越现有 code-driven 与交互式视频世界模型。

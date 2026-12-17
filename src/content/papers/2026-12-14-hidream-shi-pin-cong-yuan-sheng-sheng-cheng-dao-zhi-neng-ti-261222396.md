---
title: 'HiDream Video: Advancing Physical and Causal Intelligence from Native Generation
  to Agentic, Programmable, and Interactive Worlds'
title_zh: HiDream 视频：从原生生成到智能体可编程交互世界的物理与因果智能
authors:
- Hao Ai
- Qi Cai
- Jingwen Chen
- Yang Chen
- Chengmin Gao
- Zijian Gong
- Dong Li
- Yehao Li
- Chang Liu
- Tao Mei
affiliations:
- HiDream.ai
arxiv_id: '2612.22396'
url: https://arxiv.org/abs/2612.22396
pdf_url: https://arxiv.org/pdf/2612.22396
published: '2026-12-14'
collected: '2026-12-17'
category: Multimodal
direction: 视频生成 · 物理因果 · Agent 世界模型
tags:
- Video Generation
- World Model
- Agent
- Causal Reasoning
- Diffusion RL
- Benchmark
one_liner: 提出 HiDream-O1-Video 与 HiDream-A1，通过多层次因果绑定与可编程智能体世界提升视频生成物理因果一致性
practical_value: '- **因果绑定方法可迁移至用户行为建模**：将用户偏好演化分解为结构、分布、偏好三层因果约束，对应推荐系统中的长期兴趣结构、短期分布偏移、偏好优化，再结合
  RLHF 或扩散奖励做端到端优化。

  - **可编程环境与持久世界状态启发电商用户模拟器**：用 coding agent 显式维护用户状态、商品属性、行为规则，支持持续干预与反事实场景生成，可用于策略评估和
  offline RL 训练。

  - **实体世界记忆对应细粒度用户记忆**：维护 entity-grounded 状态（购物车、类目偏好、价格敏感度），配合语义 rollout 引导下一步动作预测，提升推荐序列的连贯性。

  - **API World Bench 的评估思路值得借鉴**：构建反事实评估集，检验模型在干预（价格变动、促销、改规则）后的因果响应，弥补传统离线指标对因果能力的盲区。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

**动机**：当前视频生成模型视觉保真度提升显著，但缺乏对物理动态和因果后果的真实建模，导致生成内容不合物理规律或因果链条断裂。

**方法关键点**：HiDream-O1-Video 通过结构、分布、偏好三个层次的因果绑定增强事件连贯性，包括事件编排、原生文本-视频-音频同步生成，以及基于多模态奖励的扩散强化学习；支持 5-20 秒 1080p 内容自适应生成。HiDream-A1 进一步将目标扩展到智能体、可编程、交互式世界：coding agent 构建可执行环境，修改实体状态、物理参数和行为规则，持续干预更新持久世界状态；语义 rollout 引导视频扩散，实体世界记忆保证视觉连续性。

**关键结果**：HiDream-O1-Video 在 VBench 以总分 89.74 排名第一；在 Artificial Analysis 的 Image-to-Video 竞技场中无音频排名第四（Elo 1131），有音频排名第九（Elo 1129）。在新构建的 API World Bench（38 个任务族、1064 个 episode）上，HiDream-O1-Video 得分 62.4，HiDream-A1 达到 82.7，显示显式机制和保留世界状态带来的显著提升。

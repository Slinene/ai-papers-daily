---
title: 'RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for
  Robot-Use Agents'
title_zh: RUA-R1：跨异构模拟器扩展机器人操作智能体的强化学习
authors:
- Zhexuan Xu
- Yuchen Yan
- Zuojun Li
- Ke Cheng
- Changwei Peng
- Hao Lin
- Chunyang Zhu
- Zhen Guo
- Zhanpeng Huang
- Ranwen Jia
affiliations:
- Tsinghua University
- Striding AI
- Infinigence-AI
- Sichuan University
- Xi'an Jiaotong University
arxiv_id: '2612.41437'
url: https://arxiv.org/abs/2612.41437
pdf_url: https://arxiv.org/pdf/2612.41437
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: 机器人智能体 · 跨模拟器强化学习
tags:
- Robot-Use Agent
- Reinforcement Learning
- Sim-to-Real
- Vision-Language Model
- Generalization
- Distributed RL
one_liner: 用纯在线RL在7个模拟器/5个引擎/10种机器人上训练27B VLA，实现80%平均成功率与零样本迁移
practical_value: '- 多环境训练多样性可视为更强的 domain randomization：在电商/推荐 Agent 训练中，把不同页面结构、商品类目、用户意图视作异构环境，统一
  observation/action space 与共享坐标系，能提升跨场景零样本泛化。

  - DAGPO 的 frontier curriculum 对在线探索有直接启发：按当前 policy 的能力边界动态采样长尾/难例任务，而不是固定分布，适合推荐、客服
  Agent 在长尾场景持续提升。

  - 异步 rollout 与策略优化解耦：若不同会话/环境耗时差异很大（例如电商 RAG 检索 vs 多轮对话），可参考 RUA-Infra 的做法，慢环境单独缓冲、不全等待，避免训练空转。

  - 注意：本工作领域为机器人，物理/视觉随机化与推荐系统的特征空间不同，直接迁移有限；但“扩大训练域 + 前沿采样”的 scaling 思路对任意在线 RL Agent
  都有用。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

**动机：** 单一模拟器共享同一物理模型，跨模拟器引入外观、动力学、本体差异，能提升泛化但增加训练难度。

**方法：** 基于 Qwen3.8-27B，用纯在线 RL 在 13,890 个交互场景上训练，覆盖 7 个模拟器、5 个物理引擎、10 种机器人。RUA-Harness 通过 3D 几何感知、action chunking、共享坐标系支持跨本体探索；RUA-Infra 用异步 rollout 平衡高达 20 倍的 episode 时长差异；DAGPO 将异步策略优化与 progressive frontier curriculum 结合，动态采样能力边界附近的任务。

**关键结果：** 在 LIBERO、LIBERO-PRO、RoboLab-120、RoboTwin 2.0 上平均成功率 80.0%，比基座提升 60.1 pp；LIBERO 89.0%，零样本 LIBERO-PRO 88.3%，同时保持多模态、数学、编程能力。控制实验显示：固定更新预算下，更多模拟器提升样本效率和迁移；随交互规模扩大，固定域均匀训练快速饱和，而更宽的模拟器/任务覆盖 + frontier sampling 能持续提升。最终零样本迁移到 4 个单臂/双臂物理机器人平台，与 GPT-6 Astra 配对试验表现相当，端到端速度最高快 3.1 倍。

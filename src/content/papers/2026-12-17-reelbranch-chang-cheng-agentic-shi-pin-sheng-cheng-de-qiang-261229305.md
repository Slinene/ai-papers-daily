---
title: 'ReelBranch: Reinforcement Learning for Long-Horizon Agentic Video Generation'
title_zh: ReelBranch：长程 Agentic 视频生成的强化学习框架
authors:
- Hao Shi
- Yongxin Guo
- Xingyuan Bu
- Shilong Li
- Hao Zhou
- Kai Fan
- Qiangpeng Yang
- Shilei Wen
affiliations:
- Tsinghua University
- The Chinese University of Hong Kong, Shenzhen
- Beijing University of Posts and Telecommunications
arxiv_id: '2612.29305'
url: https://arxiv.org/abs/2612.29305
pdf_url: https://arxiv.org/pdf/2612.29305
published: '2026-12-17'
collected: '2026-12-18'
category: Training
direction: 长程 Agent 视频生成强化学习
tags:
- Reinforcement Learning
- Long-Horizon
- Credit Assignment
- Agent
- Video Generation
one_liner: ReelBranch 通过局部信用分配和异步更新，在长程 Agentic 视频生成中实现无需渲染多个视频的策略更新
practical_value: '- 长程多步 Agent 任务（对话式推荐、多轮 query 优化）的 RL 训练中，中间步骤缺乏 reward 的问题可用「冻结的已打分续作银行
  + 相似度加权」估计局部 advantage，避免每步完整 rollout，显著降低样本成本。

  - CacheTree 对语义相似路径聚类后按固定预算分配分支探索，适合在有限计算下平衡探索与利用，可直接借鉴到多臂老虎机式场景或 A/B 测试分支选择。

  - AsyncFlow 将策略更新与后台 rollout 解耦异步执行，利用旧策略样本指导后续比较，适合在线推荐系统在延迟敏感的推理环境训练，实现训练与推断并发。

  - 理论部分给出 reward 估计误差条件边界，可用于指导设计估计器时的采样数量与置信度，对工程实现有参考意义。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

动机：长程 agentic 视频生成中 terminal reward 对单个工具调用提供有限监督，直接评估替代动作需渲染并打分多个视频，成本极高。

方法关键点：ReelBranch 在每个训练 checkpoint 比较同一工具的替代参数，使用 frozen bank of scored continuations 的相似度加权估计来近似局部优势；CacheTree 对语义相似路径聚类，分配固定分支预算；AsyncFlow 将策略更新与后台 rollout 重叠，后台分数用于后续比较。同时推导了 reward 估计误差及其对局部优势影响的条件边界。

关键结果数字：ReelBranch RL 在九个配置中三项指标均排名第一，较基础模型 Qwen3.8-27B 在 VBench (6D)、ViMax-Bench、VBench-Long (6D) 分别提升 4.64、5.28、4.08 分。

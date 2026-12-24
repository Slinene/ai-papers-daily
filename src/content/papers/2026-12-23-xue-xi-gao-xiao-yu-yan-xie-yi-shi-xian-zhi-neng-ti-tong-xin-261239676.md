---
title: Learning Efficient Linguistic Protocols for Agent Communication
title_zh: 学习高效语言协议实现智能体通信
authors:
- Zheng Wei Lim
- Ivan Titov
affiliations:
- University of Amsterdam
- University of Edinburgh
arxiv_id: '2612.39676'
url: https://arxiv.org/abs/2612.39676
pdf_url: https://arxiv.org/pdf/2612.39676
published: '2026-12-23'
collected: '2026-12-24'
category: MultiAgent
direction: 多智能体通信协议优化
tags:
- Multi-Agent Communication
- LLM Agents
- Communication Efficiency
- Protocol Learning
- Speculative Decoding
- Diffusion Language Model
one_liner: 提出 ELPAC 框架，通过课程式反思优化学习可读通信协议，在保持性能下降低 64% token 用量
practical_value: '- 在电商搜索/推荐多 Agent 协作（如 query 理解、召回、排序 Agent 间传意图/候选/策略）中，可借鉴 ELPAC
  的通信效率三因素：除了 sender 输出长度，显式惩罚 receiver 推理开销与架构解码效率，避免只做简单 prompt 压缩导致下游 Agent 负担过重。

  - 实施上无需更新模型参数，用课程式反思优化在少量任务上自动搜索更紧凑的自然语言协议模板；协议仍可读，便于线上审核与调试，适合生产环境快速迭代。

  - 若生成后端采用 speculative decoding 或 diffusion LM，可在优化目标中加入解码层指标（每验证轮接受 token 数、每去噪步生成
  token 数）来获得额外 8-22% 的加速，这对高并发在线推理降本有直接意义。

  - 论文发现训练期加入 receiver reasoning feedback 即使推理时不开启也能提升跨任务泛化或 token 效率，提示业务中可在离线优化阶段利用高成本接收方反思信号，上线时移除该开销，兼顾效果与低延迟。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM Agent 间自然语言通信常冗余冗长，带来生成与处理开销，并占用上下文容量。已有方法多只关注缩短消息长度，忽略接收方推理负担和不同架构的解码成本差异。

**方法关键点**：提出 ELPAC，一个轻量框架，同时考虑三个通信效率维度——发送方输出长度、接收方处理努力、架构特定解码效率。通过课程式反射优化（curriculum-based reflective optimization）学习人类可读的通信协议，不更新模型参数。反射阶段利用接收方推理反馈评估协议难度，课程逐步增加任务复杂度。

**关键结果**：在 5 个通信密集任务、5 种模型配置上，ELPAC 平均减少输出 token 用量 64%，同时保持整体任务性能。消融显示，接收方推理反馈可提升跨任务泛化或 token 效率，即使推理时禁用该反馈也有效。除 token 节省外，ELPAC 使 DiffusionGemma 每去噪步生成 token 数增加 74%，并使 speculative decoding 模型每验证轮平均接受 token 数提升 8–22%。

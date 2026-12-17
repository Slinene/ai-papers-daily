---
title: 'Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic
  Single-view 3D Reconstruction'
title_zh: Mathes：多智能体工具编排与演化策略的3D重建框架
authors:
- Cheng Wan
- Yongsen Mao
- Zhiyang Dou
- Haiping Wang
- Yiheng Zhang
- Guanghui Ma
- Minhua Xu
- Yuanzhi Gan
- Yuan Liu
- Wenping Wang
affiliations:
- The Hong Kong University of Science and Technology
- Massachusetts Institute of Technology
- Tencent
- Texas A&M University
arxiv_id: '2612.10899'
url: https://arxiv.org/abs/2612.10899
pdf_url: https://arxiv.org/pdf/2612.10899
published: '2026-12-06'
collected: '2026-12-17'
category: MultiAgent
direction: 多智能体工具编排与经验演化
tags:
- Multi-Agent
- Tool Orchestration
- 3D Reconstruction
- Coding Agent
- Evolving Strategies
- Experience Bank
one_liner: 多智能体工具编排结合经验演化策略，提升编码智能体单视图3D重建准确性与泛化性
practical_value: '- 将复杂任务拆分为专门的子代理（subagent）负责标准化工具链的编排与结果自检，主代理只做高层决策和综合，可降低主 LLM
  的上下文长度和 tool-calling 出错概率。在电商搜索推荐中可尝试：query 理解、召回、重排各由子代理负责，主代理做流量分发与策略融合。

  - 经验银行（Experience Bank）记录“问题-尝试修复-效用”，并演化出可复用策略引导后续修复优先级。推荐系统线上效果波动时，可以建立类似的诊断-修复经验库，让
  Agent 优先调用历史上成功率高的修复动作，减少无效尝试。

  - 将底层模块（模型、数据处理器、特征抽取等）封装为统一接口的标准工具砖块（tool bricks），允许 Agent 动态组合管线，而非硬编码流程。有利于快速实验不同推荐链路，例如让
  Agent 根据场景自动选择召回与排序模块。

  - 框架与具体基础模型解耦，实验显示在不同 foundation models 和 coding harness 上均一致提升，表明多智能体编排层可以作为独立中间件，业务中可先构建稳定的
  Agent 编排层，再灵活替换底层 LLM，降低模型升级成本。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：编码智能体在单视图3D重建中主要依赖2D观察，导致空间不一致、细节缺失、物理不合理；专用3D模块可弥补2D-3D差距，但现有方法把编码智能体限制在预定义管线的有限阶段，束缚其能力。

**方法关键点**：Mathes 是一个多智能体工具框架，允许编码智能体灵活编排3D模块并通过经验持续改进。3D子智能体自主将标准化3D工具砖（tool bricks）编排成可执行管线，审查结果，向主智能体返回可靠的3D证据，降低工具编排开销。同时设计演化顾问（evolving advisor），把过往重建问题与修复结果抽象成可重用策略，引导智能体优先尝试有希望的修复。

**关键结果**：在 Mathes-Bench 上，Mathes 在多个指标上超过 GPT-6 Astra，且在不同基础模型与编码 harness 上一致优于其他方法，证明框架与具体模型解耦，具备较强泛化性。

---
title: 'PLAMI: Efficient Robot Agents for Long-Horizon Manipulation'
title_zh: PLAMI：面向长程操作的高效机器人智能体框架
authors:
- Sara Pieri
- Paul Pacaud
- Josef Sivic
- Shizhe Chen
- Cordelia Schmid
affiliations:
- Inria, École normale supérieure, CNRS, PSL Research University
- Czech Institute of Informatics, Robotics and Cybernetics, Czech Technical University
  in Prague
arxiv_id: '2612.19034'
url: https://arxiv.org/abs/2612.19034
pdf_url: https://arxiv.org/pdf/2612.19034
published: '2026-12-10'
collected: '2026-12-17'
category: Agent
direction: Agent 与 VLA 协同规划监控干预
tags:
- Agent
- VLA
- Long-Horizon Manipulation
- Execution Feedback
- Selective Intervention
- Cost Efficiency
one_liner: 通过规划-监控-干预协调冻结VLA，提升长程操作成功率并大幅降低推理成本
practical_value: '- 架构借鉴：将 LLM/Agent 作为编排层，冻结专用模型（如推荐模型、VLA）作为执行器；Agent 只负责规划、监控与干预，避免直接生成低层动作，显著降低推理成本。

  - 监控机制：构造结构化执行报告（步骤、停止条件、关键事件、本体感知）和紧凑视觉摘要（关键帧），让 LLM 评估每个子任务的进展并诊断失败；在推荐 Agent
  pipeline 中可记录每个子任务的输入/输出/中间状态，失败时由 LLM 诊断是 retry 还是切换策略。

  - 选择性干预：先重试原始策略，重试不足再介入直接控制；推荐系统中可先重试推荐模型或调整参数，仍失败后再触发 LLM 直接改写候选项或生成推荐理由。

  - 无特权反馈：所有决策仅基于可观测信息，不依赖环境 ground truth；电商中避免使用未来转化等泄漏信号，Agent 决策应只基于当前上下文和历史日志。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：VLA 执行动作高效，但长程推理和失败恢复能力有限；通用 agent 推理与适应能力强，但直接控制机器人推理开销巨大。需有效接口协调执行、反馈与恢复。

**方法关键点**：PLAMI 框架分三步——PLAN 将任务分解为子任务，调用冻结 VLA 策略执行；MONITOR 通过结构化执行报告（执行步骤、停止条件、夹爪事件、本体感知）和紧凑视觉摘要（关键帧）评估进度并诊断失败；INTERVENE 决定重试策略或通过深度/相机/本体感知的直接控制进行纠正。所有决策仅依赖机器人可访问信息，无特权环境状态或成功信号。

**关键结果**：RoboCasa365 上成功率提升 16.7 点，推理成本较基础工具 agent 降低 3.6 倍；RoboVoLo 提升 43.0；真实 UR5 机器人提升 82.0（12.0→94.0）。消融验证执行反馈对监控和选择性干预的贡献。

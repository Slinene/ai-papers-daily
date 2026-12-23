---
title: 'AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction
  and Standing Roles'
title_zh: AstraBrain-Agent：面向持续人机交互的实时Agent机器人架构
authors:
- Wei Wang
- Xinchen Yu
- Junchen Zhu
- Chunze Lin
- Qing Luan
- Li Yi
affiliations:
- Galbot
- Tsinghua University
arxiv_id: '2612.30173'
url: https://arxiv.org/abs/2612.30173
pdf_url: https://arxiv.org/pdf/2612.30173
published: '2026-12-17'
collected: '2026-12-23'
category: Agent
direction: 实时 Agent 双速率运行时与容错设计
tags:
- agentic robotics
- dual-rate runtime
- fault isolation
- event-sourced memory
- proactive interaction
- LLM
one_liner: 提出故障隔离的双速率Agent运行时，保障机器人在持续人机交互中稳定决策并避免过期输出
practical_value: '- 双速率运行时解耦：把需要快速响应的在线模块（如实时排序、对话兜底）与耗时推理（如用户意图理解、策略更新）分离，避免长尾 LLM
  调用阻塞交互，对应推荐/对话 Agent 中的 System 1/2 设计。

  - 事件源记忆与输出所有权：用单调事件 ID 或版本号做“输出租约”，防止过期决策覆盖新状态，可迁移到电商实时推荐流（如用户已刷新页面后丢弃旧 rerank 结果）。

  - 声明式技能与 guardrails：将工具/动作封装为带前置条件与安全边界的声明式接口，确保 LLM 只能调用允许范围内的操作，适合电商 Agent 工具调用管控。

  - 固定 base model 做架构消融：评估时冻结 LLM 参数，隔离架构贡献，推荐领域做 Agent 架构对比时可借鉴该方法。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有 agentic robotics 系统多面向单任务、物体操作、固定目标，执行中可暂停推理。但迎宾导购、主动搭话等“站立角色”机器人需在开放共享空间持续运行，环境不断变化，用户可能打断或修改请求，因此需要能同时处理实时交互与背景角色维护的运行时架构。

**方法关键点**：提出故障隔离的双速率运行时，受五个显式不变量约束。System 1 处理实时口语交互和安全停止，System 2 异步管理长期角色目标。运行时组合：有界事件源记忆、输出的因果所有权（防止过期决策生效）、声明式技能与强制 guardrails。架构与技能执行器解耦，可跨机器人本体复用。实验固定基础模型参数，单独评估架构贡献。

**关键结果**：在机器人长时运行中，架构保持稳定，并发推理期间前台交互延迟无明显增加；消融实验证实自行动溯源与任务引导的有效性；还给出了保持环境活跃的可复现评估协议，并用 minimal-pair 基准评估主动社交交互。

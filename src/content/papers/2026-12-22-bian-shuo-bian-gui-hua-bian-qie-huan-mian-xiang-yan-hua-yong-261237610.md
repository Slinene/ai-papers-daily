---
title: 'Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting
  on Evolving User Intent'
title_zh: 边说边规划边切换：面向演化用户意图的基准与交互式 Agent 外壳
authors:
- Geyi Fan
- Yuji Wang
- Yi Su
- Tong Zhang
- Shilin Ma
- Mu Lin
- Peilang Zou
- Yansong Tang
affiliations:
- Tsinghua Shenzhen International Graduate School, Tsinghua University
arxiv_id: '2612.37610'
url: https://arxiv.org/abs/2612.37610
pdf_url: https://arxiv.org/pdf/2612.37610
published: '2026-12-22'
collected: '2026-12-28'
category: MultiAgent
direction: 多智体协作与语音任务切换
tags:
- Agent Harness
- VLA
- Task Switching
- Scene Memory
- Self-Improvement
- Benchmark
one_liner: 提出 Talk2Switch 基准与 SHINE 多 Agent 框架，通过共享时序场景记忆和递归自改进大幅提升非重置任务切换成功率
practical_value: '- **共享时序场景记忆**：在对话式推荐或多轮 query 改写中，把上下文/环境快照按时间戳存入统一 memory，供 planning、verification、recovery
  等多个 Agent 共用，避免各 Agent 各自维护状态导致漂移。

  - **角色化 Agent 拆分**：将单一 Agent 拆成 wording、planning、verification、recovery 四个职责单一的角色，用不同
  prompt 引导。电商场景可借鉴到意图理解链路，如 query 纠错、约束确认、候选重排分别由不同 Agent 处理，降低整体失败率。

  - **双指标评估**：Instruction Success Rate 区分“最终目标是否达成”与“交互过程管理动作是否正确”，适合评估对话式推荐系统，定位失败发生在理解、规划还是执行环节。

  - **递归自改进管道**：用失败反馈筛选演示数据，迭代清洗低质量样本再微调执行器。生成式推荐或 Agent 策略训练时，可借鉴这种做法提升数据质量与策略鲁棒性。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：现有 VLA 任务切换方法缺乏语音交互，音频条件机器人系统又忽略交互历史与物理约束。用户口头修改任务时，机器人需要在非重置环境下从先前动作留下的状态继续规划并切换任务。

**方法关键点**：
- 构建 **Talk2Switch** 基准：包含 LIBERO-Goal-Switch（非重置任务切换）和 Audio-Switch（语音交互）。
- 定义 **Instr. SR**：修订目标是否达成且所有执行约束是否满足；**Inter. SR**：任务管理动作或对语音请求的回答是否正确。
- 提出 **SHINE** 交互 Agent 外壳：wording、planning、verification、recovery 四个 Agent 使用角色专用 prompt，共享 time-indexed scene memory 引导 VLA 执行器。
- 开发 **RSI** 递归自改进管道：通过失败反馈精炼演示数据收集，用这些数据微调 VLA 执行器以适应非重置任务切换。

**关键结果**：
- 微调后的 π0.5 执行器在 LIBERO-Goal-Switch 上 Instr. SR 绝对提升 **63.83%**（相比原始 π0.5）。
- 在 Audio-Switch 上，SHINE 相比 ASR+Agent 基线，Inter. SR 绝对提升 **41.19%**。

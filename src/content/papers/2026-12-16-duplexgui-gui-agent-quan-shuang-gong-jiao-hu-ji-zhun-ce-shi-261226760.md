---
title: 'DuplexGUI: Benchmarking Full-Duplex Interaction for GUI Agents'
title_zh: DuplexGUI：GUI Agent 全双工交互基准测试
authors:
- Haowen Hu
- Liuxin Zhang
- Hui Li
- Pengzhou Cheng
- Zhuosheng Zhang
affiliations:
- Shanghai Jiao Tong University
- Lenovo Group Limited
- Shanghai University
arxiv_id: '2612.26760'
url: https://arxiv.org/abs/2612.26760
pdf_url: https://arxiv.org/pdf/2612.26760
published: '2026-12-16'
collected: '2026-12-17'
category: Agent
direction: GUI Agent 全双工交互评估基准
tags:
- Full-Duplex Interaction
- GUI Agent
- Benchmark
- User Feedback
- Task Coordination
- Evaluation
one_liner: 构建 DuplexGUI 基准，评估 GUI Agent 在执行中与用户双向沟通的响应性、主动性与任务协调能力，揭示理解到执行的显著差距。
practical_value: '- 在对话式推荐/购物助手等 Agent 系统中引入全双工交互模式，允许用户在任务执行中实时插入新需求，系统需具备状态感知的干预能力，而不是等当前步骤跑完再响应。

  - 评估交互式 Agent 时，将“用户意图理解”和“任务执行结果”解耦：论文发现 collaborative frontends 即使理解了用户输入，执行成功率也仅
  18.18-34.48%，说明单独看意图识别准确率会高估系统能力。

  - 设计干预策略时避免两个极端：冗余提问和错过干预。可以采用配对上下文训练或规则约束，在需要澄清时精准提问，在明显冲突时直接执行干预，提升用户体验。

  - 任务切换与恢复是重点：在电商场景中用户可能临时插入“先看另一个商品”，系统需要保存当前任务状态并在返回后继续完成原任务，需设计上下文保留机制（如 memory
  或状态快照）。'
score: 7
source: arxiv-cs.HC
depth: abstract
---

**动机**  
现有 GUI Agent 评估假设任务需求在执行过程中固定不变，但真实场景中用户意图和界面状态会持续演化，需要双向交互：用户的新反馈指导后续操作，GUI 观察结果触发澄清或干预。  

**方法关键点**  
DuplexGUI 是首个面向 GUI Agent 的全双工交互基准，覆盖 web、mobile、desktop 三类环境，包含五个任务、2831 个固定交互实例及模型特定的协调情节。基准将交互决策与执行结果分离，通过配对上下文评估是否需要干预，并检查 Agent 在适配或切换任务时是否保留原始需求和进度。评估了八种系统，包括框架型、协作型和原生全双工配置。  

**关键结果数字**  
- 协作前端正确理解的用户更新中，仅 18.18-34.48% 被成功执行，表明理解到执行存在显著鸿沟。  
- 配对评估同时暴露了漏干预（missed interventions）和冗余提问（redundant questions）。  
- 协调情节显示 Agent 常无法遵循优先级、完成恢复的工作。  

结论指出需要关注沟通如何影响持续执行，状态感知干预、有效任务重定向和上下文保留是全双工 GUI Agent 的核心挑战。

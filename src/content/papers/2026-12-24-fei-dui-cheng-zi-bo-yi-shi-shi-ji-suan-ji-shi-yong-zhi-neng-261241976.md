---
title: Real-Time Computer Use Agents with Asymmetric Self-Play
title_zh: 非对称自博弈实时计算机使用智能体
authors:
- Rongjie Huang
- Ao Qu
- Kaichen Zhou
- Paul Pu Liang
affiliations:
- Massachusetts Institute of Technology
arxiv_id: '2612.41976'
url: https://arxiv.org/abs/2612.41976
pdf_url: https://arxiv.org/pdf/2612.41976
published: '2026-12-24'
collected: '2026-12-29'
category: MultiAgent
direction: 非对称 executor-supervisor 实时 CUA 优化
tags:
- Computer-Use Agent
- Asymmetric Self-Play
- RL
- Executor-Supervisor
- Latency Optimization
one_liner: 4B执行器与27B监督器异步协作，通过自博弈RL提速桌面任务2.14倍且分数提升3点
practical_value: '- 实时交互场景（电商直播客服、抢购助手、实时推荐解释）可采用小模型执行大模型异步监督的架构：小模型以低延迟直接操作用户界面或调用工具，大模型在后台做规划和纠错，不阻塞执行，显著降低端到端延迟。

  - 多模型协作不能只靠 prompt 编排，可通过 self-play RL 让 supervisor 和 executor 互相适应：交替冻结一方更新另一方，共享任务成功奖励加步数惩罚，使
  supervisor 学会针对 executor 能力调整指导粒度，executor 学会利用指导。

  - 奖励设计上将任务成功与步数/时间挂钩（R=S(1+λ(1-N/H))）可有效诱导策略减少冗余动作；在推荐/对话 Agent 中可类似加入轮次惩罚来优化交互效率。

  - 上下文管理可复制：执行器只保留最近 4 个观察截图但保留文本动作历史，监督器最多 6 张去重截图，避免多模态上下文爆炸；工程上采用非阻塞的 plan/watch
  调用 + 阻塞的 review/takeover，控制大模型介入频率。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机

实时交互环境（如抢票、游戏、在线协助）要求 Computer-Use Agent 在环境不断变化时快速行动。小模型推理延迟低但规划、纠错能力不足；大模型能力强但串行推理会阻塞执行，失去实时性。现有编排框架多靠 prompt 固定角色，未训练模型互相适应，且小模型每步等待大模型，速度优势被抵消。

## 方法关键点

- **非对称 executor-supervisor 架构**：4B 执行器负责 GUI 与 Python/Bash 编码动作，27B 监督器提供计划、纠正指导、完成审查，并在困难任务时接管。监督器异步运行，其响应在执行器决策边界合并，执行器不等待大模型回复。
- **协作自博弈 RL**：先在角色特定 rollout 上 SFT 预热，然后进入多轮 RL。每轮先冻结 4B 执行器更新 27B 监督器，再冻结更新后的监督器更新 4B 执行器，使双方策略互相适应。
- **奖励设计**：共享奖励 R = S(τ)[1 + λ(1 − N(τ)/H)]，在任务成功分 S 基础上按步数 N 给予奖励加成，λ=1，H=150，显式优化完成速度。
- **上下文压缩**：执行器最多保留 4 张历史截图但保留文本动作历史；监督器接收当前截图加最多 5 张去重截图。
- **异步控制流程**：plan/watch 非阻塞，review/takeover 阻塞；连续 6 次 intervene 触发接管，由 27B 直接操作最多 8 步后交还。

## 关键实验与结果

- 在 cua-speedrun 协议下，OSWorld-Verified 得 65.6%，耗时 146.2s；相比 27B-only 基线提速 2.14×，分数还提升 3.0 个百分点；相比 EvoCUA-32B 分数高 4.0 点，时间快 3.1%。
- OSWorld 2.0 得 26.5%/2568.5s，比 27B-only 提速 1.67×；比 4B-only 分数从 3.2% 提升到 26.5%。
- 零样本 Realtime-Bench 得 35.0% 总成功率（web 41.7%，game 25.0%），超过所有对比的通用和专用 CUA 模型。
- 消融显示去掉步数奖励后 OSWorld-Verified 时间增加 13.1%，OSWorld 2.0 增加 15.0%；去掉纠正指导、完成审查、接管分别显著降分。

## 最值得记住的一句话

非对称的小执行器 + 大监督器异步协作，并用自博弈 RL 让两者互相适配，能在不牺牲任务成功率的前提下大幅压缩实时交互延迟。

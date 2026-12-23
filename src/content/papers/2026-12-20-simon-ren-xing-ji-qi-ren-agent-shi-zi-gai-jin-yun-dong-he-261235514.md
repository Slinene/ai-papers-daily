---
title: 'Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots'
title_zh: SIMON：人形机器人 Agent 式自改进运动合成框架
authors:
- Runpei Dong
- Xialin He
- Saurabh Gupta
- C. Karen Liu
affiliations:
- UIUC
- Amazon FAR
- Stanford University
arxiv_id: '2612.35514'
url: https://arxiv.org/abs/2612.35514
pdf_url: https://arxiv.org/pdf/2612.35514
published: '2026-12-20'
collected: '2026-12-23'
category: Agent
direction: 机器人 Agent 自我改进运动合成
tags:
- Agentic Learning
- Motion Synthesis
- Humanoid Robots
- Self-Improvement
- Code as Representation
- Sim-to-Real
one_liner: 以代码为可编辑运动表征，结合物理验证与语言递归自改进，实现人形机器人零权重更新多任务运动控制
practical_value: '- 把「代码」作为可编辑、可验证的中间表征：推荐/广告 Agent 可用 SQL/DSL 生成策略或特征，便于失败诊断、回滚和逐步修正，优于直接产出自然语言。

  - 分离高层规划与底层执行器：规划器生成可执行程序，执行器（tracker）负责落地并返回量化反馈，类比推荐系统中 planning 与 serving 解耦，便于独立优化。

  - 语言递归自我改进：将验证过的反思、工具和技能蒸馏为可迁移上下文，无需权重更新，可用于构建 Agent memory/skill library，实现新任务冷启动与少样本迁移。

  - 引入自动验证闭环：物理验证器 HERO-S 提供可扩展的反馈信号；推荐场景可对应离线仿真、回放评估或受控 A/B，先闭环迭代再上真实流量，降低试错成本。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：人形机器人全身运动控制高自由度、动力学复杂，传统强化学习或轨迹优化依赖大量先验与演示，跨形态迁移能力差。SIMON 探索利用编码 Agent 的推理、工具使用与持续学习，从零仅凭语言指令实现多任务运动合成。

**方法关键点**：核心是将全身运动表示为可编辑 Python 代码，生成 50Hz 关节轨迹；由物理验证器 HERO-S（odometry-aware global tracker）执行并返回实际运动结果。通过比较运动学参考与物理执行，定位运动学-动力学不匹配；失败后用语言递归反思，把验证过的修复策略、工具与技能蒸馏为可迁移上下文，全程不更新网络权重。

**关键结果**：仿真 1,856 个场景单会话/组解决 98.4%，八组累计 100%，超过 learned-walking agent 的 76.5% 和 local tracker 的 56.6%；迁移上下文将首次操作成功率从 34.7% 提升至 77.3%。公开 SIMPLE 基准 89/90 agent-free（在线 90/90），优于 ATLAS（87/90）和最佳 100-demo 策略（84/90）；HumanoidDojo 40 任务达到 48.3%（vs 最佳 50-demo 策略 30.8%、GPT-6-Astra 4.8%）。真实硬件：生成约 600K episodes 支撑 agentic sim-to-real，真实试验 53/60；无需仿真，测试时 RGB-D 学习六类两阶段任务 60.0%，五个未见任务 54.0%；运动重定向提升 +2.1%~+4.8%。

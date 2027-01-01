---
title: 'Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use'
title_zh: Youtu-VL-GUI：面向高性能计算机使用的紧凑纯 GUI 智能体
authors:
- Zhixiang Wei
- Yongxiang Hua
- Yunhang Shen
- Zhangquan Chen
- Mingkong Tang
- Haodong Lin
- Zewen Ding
- Zhouyang Jiang
- Kai Wang
- Deqiang Jiang
affiliations:
- Tencent
arxiv_id: '2612.48633'
url: https://arxiv.org/abs/2612.48633
pdf_url: https://arxiv.org/pdf/2612.48633
published: '2026-12-29'
collected: '2027-01-01'
category: Agent
direction: GUI-only 计算机使用智能体
tags:
- GUI Agent
- Computer Use
- Reinforcement Learning
- Supervised Fine-tuning
- Multi-platform
one_liner: 开放紧凑 GUI-only 智能体，仅靠屏幕、鼠标和键盘在三大桌面平台达到与更大模型竞争的性能
practical_value: '- 统一交互循环的工程化思路值得借鉴：数据采集、训练、评估共用同一套 GUI 交互 harness，避免分布偏移，电商/广告场景若需操作多平台后台（如投放平台、选品工具）可复用此架构。

  - 用 prefix tree 对多步轨迹做 turn-level credit assignment，可实现更细粒度的 RL 训练信号；在搜索推荐 Agent
  的多轮交互（如多轮对话推荐、query 改写）中可用于区分有效转折。

  - 先短后长的课程式 SFT + 与 base model merge 恢复通用能力，是一种低成本保留泛化性的做法，适合在业务小模型上注入特定 Agent 技能。

  - 纯 GUI 控制不依赖内部 API，对封闭第三方系统（如外部广告平台、电商后台）的自动化有借鉴意义，但需考虑延迟与稳定性。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：LLM 正从问答走向操作计算机，现有路线分 CLI 和 GUI 两类。GUI 路线只依赖屏幕、鼠标和键盘，用户可实时监督和纠正，但开源模型在纯 GUI 控制下仍落后于闭源系统，且强结果常依赖 shell 或应用 API，无法回答“仅屏幕能走多远”。

**方法关键点**：构建可程序化校验结果的任务；对经验证的演示轨迹挑选 turn 进行 SFT，从短上下文渐进到长上下文；将微调模型与 base model 合并以恢复通用能力；在真实桌面环境用 RL 训练，并利用 prefix tree 对每个 turn 分配 credit；统一 harness 驱动数据采集、训练和评估。

**关键结果**：在 macOS 上 MacAgentBench 75.0%、MacArena 89.6%，领先开源模型；Ubuntu 上 OSWorld2.1 长时任务 GUI-only 得分 56.1%；Windows Agent Arena 67.5%；激活参数量仅为最强开源智能体的很小一部分。

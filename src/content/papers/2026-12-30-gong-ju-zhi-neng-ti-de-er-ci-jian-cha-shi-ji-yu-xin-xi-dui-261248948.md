---
title: 'When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution
  Checks'
title_zh: 工具智能体的二次检查：时机与信息对预执行检查的影响
authors:
- Yiming Liu
- Ziyue Zhang
- Kepeng Zhou
- Xin Yu
- Chongle Pan
- Jie Cao
affiliations:
- University of Oklahoma
- INRIA
arxiv_id: '2612.48948'
url: https://arxiv.org/abs/2612.48948
pdf_url: https://arxiv.org/pdf/2612.48948
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 工具型Agent预执行检查的时机与信息设计
tags:
- Tool-Using Agents
- Pre-Execution Checks
- Self-Correction
- BFCL
- τ-bench
- Dry Run
one_liner: 分离二次检查的时机与信息，发现首次错误前检查最有效、dry-run错误提示有效、终止回复检查贡献最大
practical_value: '- 在Agent执行可能改变外部状态的动作前，优先把“二次检查”放在**首次错误发生前**；一旦已执行过错误，后续检查收益极低，避免浪费推理资源。

  - 对会被环境拒绝的调用（如参数非法、库存不足），提前用 **dry-run 或 validation mode** 获取具体错误信息，比让模型无信息自我反思更有效；工具应返回哪个参数或前置条件出错。

  - 在Agent要**提前结束回合或回复用户**前，加一次轻量 stop check，能修复大量 premature reply 类错误，性价比显著高于逐调用检查。

  - 对“会静默执行但语义错误”的调用（如取消整个订单而非移除单项），dry-run无法发现问题，需要结合对话上下文检查器，但效果不稳定，需谨慎评估。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

## 动机
工具型Agent会直接修改订单、文件、交易等外部状态，预执行二次检查是常见安全机制。但已有检查混合了“何时看、看什么、谁来改”等多个设计选择，端到端评估无法说明哪个因素真正提升任务成功率。本文在受控实验中分离时机与信息，回答“二次检查何时有效、应展示什么信息”。

## 方法关键点
- 定义 **second look**：在提议的工具调用或终止回复执行前，引入一条新用户消息让模型重新审视，可保持、修改或询问用户。
- 在 BFCL 多轮任务和 τ-bench 零售域上，对五个开源模型（Qwen3-4B/8B/14B/32B、Gemma-4-12B）进行实验。
- 将每个提议动作打标签：correct call、rejected call、would-be first error、after first error；通过随机化 plain look 估计各标签的边际收益。
- 在保存的同一错误状态上，对比不同信息类型：oracle 的 correctness feedback / error type / gold hint，以及 deployable 的 dry-run error / provenance / stop check。
- 在线策略：每次调用加 evidence cue（dry-run error + provenance），在每回合首次回复处加 stop check。

## 关键结果
- 首次错误前检查收益最大：BFCL 上 5 个模型任务成功提升 9.5–13.5 个点；首次错误后改变至多 1.3 点。
- 仅定位错误不够：在精确错误调用处做 plain look 仅加 3.0 点，替换为 gold actions 加 38.9 点。
- rejected calls 上，dry-run error 比 plain look 加 8.1 点，接近 gold hint 的 10.0 点；但 would-be first errors 上无任何 deployable 信号可靠有效。
- 在线策略使 Qwen3-8B 的 BFCL 成功从 18.1% 提升到 39.3%，其中 stop check 贡献 14.0 点，evidence cue 再加 4.0 点。
- 不加修改迁移到 ToolSandbox 和 τ2-bench telecom/airline 有效，零售域不显著。

## 最值得记住的一句话
二次检查的价值主要在于在首次错误发生前、展示工具可验证的拒绝原因、并在回合终止前检查，而非单纯提高错误检测准确率。

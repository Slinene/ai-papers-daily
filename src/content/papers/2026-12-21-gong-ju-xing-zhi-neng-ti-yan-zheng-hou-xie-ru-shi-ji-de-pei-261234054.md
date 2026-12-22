---
title: When Tool-Using Agents Write After Verification
title_zh: 工具型智能体验证后写入时机的配对评估
authors:
- Zehua Zhang
- Han Zhang
- Shiyuan Wang
- Weilun Liu
- Yifan Yang
- Lanyu Li
affiliations:
- Independent Researcher
arxiv_id: '2612.34054'
url: https://arxiv.org/abs/2612.34054
pdf_url: https://arxiv.org/pdf/2612.34054
published: '2026-12-21'
collected: '2026-12-22'
category: Eval
direction: 工具使用 Agent 决策时机评估
tags:
- Tool-Using Agents
- Paired Evaluation
- Decision Timing
- Prompting
- Verification
- Agent Evaluation
one_liner: 配对评估工具 Agent 验证后首次写入时机，量化提示 cue 减少重复查询但增加错误提交
practical_value: '- 在订单修改、售后查询等工具型 Agent 中，只看最终成功率会掩盖“重复查询”和“到达目标后不完成”问题；可复刻其 paired
  evaluation，固定工具返回并在证据齐全后的首个写入点对比 prompt 变体。

  - 加入 completed-check cue（如在工具返回中标明“信息已完整”）能显著减少写入前重复查询（-0.80 次/continuation），并将正确首动作写入从
  74/120 提升到 94/120，适合用于降低 API 调用成本。

  - 但 cue 也会让 miss-target 首次写入从 6/120 升到 18/120，说明“催进度”会提高错误提交；业务中应把 cue 与验证 gate
  结合，或仅在低风险场景启用。

  - 同一正确写入决策在两种运行中可能一个立即写一个延迟写，因此评估 Agent 时需同时记录首次写入时机和最终完成状态，不能只比较最终轨迹。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

## 动机
工具型 Agent 在证据齐全后可能继续重复查询、提交错误更新，或到达目标后不完成。现有评估多只看最终结果，忽略写入时机和重复查询成本。

## 方法关键点
在验证后的首个写入机会进行配对评估：固定任务、模型、模拟器状态和成功的工具返回，只变化两个因素——completed-check cue 与 explicit instruction to proceed。记录首次决策是立即写入还是继续检查、写入是否命中目标、工作流是否最终完成。

## 关键结果
四组实验覆盖 480 个 continuations，来自 40 个零售和航空任务、3 个模型。在 explicit instruction 下，cue 使写入前可见重复查询平均减少 0.80 次/continuation，正确首动作写入从 74/120 提升到 94/120。Retrospective analysis 显示，净增的 20 个正确首动作写入中有 19 个来自原本未立即写入的配对。但 miss-target 首次写入也从 6/120 升至 18/120。评估暴露出写入时机提升与更新选择错误、到达目标后不完成并存的问题。

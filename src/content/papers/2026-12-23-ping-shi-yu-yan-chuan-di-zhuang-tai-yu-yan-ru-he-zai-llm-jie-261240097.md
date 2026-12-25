---
title: 'State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs'
title_zh: 平实语言传递状态：语言如何在 LLM Agent 交接中重塑工作
authors:
- Yiheng Sun
- Huifei Wang
- Yancheng Zhu
- Zhenyu Li
- Zebin Zhao
- Yifan Yuan
affiliations:
- Shenzhen University
arxiv_id: '2612.40097'
url: https://arxiv.org/abs/2612.40097
pdf_url: https://arxiv.org/pdf/2612.40097
published: '2026-12-23'
collected: '2026-12-25'
category: MultiAgent
direction: LLM Agent 交接中语言重塑工作状态
tags:
- LLM agents
- handoff
- state transfer
- natural language
- multi-agent
- evaluation
one_liner: 在 360 个任务上系统分析 LLM agent 交接语言如何通过信息压缩与重组引发状态漂移，并量化其对下游决策的影响
practical_value: '- 在推荐/广告的 agent pipeline 中，对交接文本做显式的 claim 状态标注（例如 `MUST` / `SUGGEST`
  / `OPEN`）与置信度，防止后续 agent 将用户约束降级为软性偏好或把待验证信息当作事实。

  - 对关键上下文（黑名单、预算、时间窗口、品牌要求）不要只依赖自然语言摘要传递，应附带原始 query 或结构化字段引用，确保 provenance 与 scope
  不丢失，减少 32.7% 的决策反转风险。

  - 若前序 agent 输出“暂不推荐/等待”，必须给它绑定“激活条件”或过期时间，否则后续 agent 可能持续等待错过最佳推荐时机；可在交接中加入触发信号字段。

  - 在结构化交接中突出 unresolved issues 时，建议用“问题+建议动作”而非单纯 flag，避免对后续 agent 造成过度抑制，平衡合规与行动率。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：LLM agent 在跨阶段或跨代理协作中，用自然语言交接状态，但交接必然涉及选择性压缩与重组，原始记录一旦不可见，交接文本本身成为下游决策依据。需要量化这种过程如何重塑状态并影响决策。

方法：在 6 个公开语料 360 个任务上分析单步交接中的 claim 状态变化，并设计 15 组受控变体，覆盖自然语言交互的四个类别，考察写作者传达与读者行动。

结果：16.8% 的单步交接出现非正当 claim 状态漂移，如需求降级为建议、开放问题变为结论；即使所有被查询主题仍可恢复，32.7% 的全记录决策被逆转。固定交接文本，将计划表述为承诺可提高读者遵循率，但总体准确率几乎不变。支持等待的正确交接会延续等待，即使后续证据已支持行动。结构化交接中突出未解决问题能帮助 agent 守住限制，却也会抑制合理行动。

结论：自然语言交接在传递信息的同时重塑了工作状态，需要更有意识地设计交接格式与元信息。

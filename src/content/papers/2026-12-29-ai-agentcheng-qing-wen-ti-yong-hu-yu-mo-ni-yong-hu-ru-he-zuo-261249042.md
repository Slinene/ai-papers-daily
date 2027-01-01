---
title: Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying
  Questions
title_zh: AI Agent澄清问题：用户与模拟用户如何作答
authors:
- Zihan Chen
- Di Zhu
- Zixuan Li
- Lei Nico Zheng
affiliations:
- Stevens Institute of Technology
- Columbia University
- University of Massachusetts Boston
arxiv_id: '2612.49042'
url: https://arxiv.org/abs/2612.49042
pdf_url: https://arxiv.org/pdf/2612.49042
published: '2026-12-29'
collected: '2027-01-01'
category: Eval
direction: LLM用户模拟器行为偏差与评估
tags:
- user simulation
- clarifying questions
- LLM agents
- evaluation bias
- human-agent interaction
- answer prediction
one_liner: 分析21,289个澄清问题日志，发现LLM模拟用户严重低估人类离开菜单的比例
practical_value: '- 在对话式推荐/客服等场景的离线评估中，不要只依赖LLM模拟用户：模拟用户几乎从不离开菜单（≤4%），而真实用户开发者17%、一般用户34%会输入自己的答案或放弃。评估指标必须加入“用户拒绝/忽略”行为建模。

  - 若必须用LLM模拟用户，应先让模型决定是否接受澄清菜单，再选择选项；当agent一次提出多个问题时，人类倾向于整体决策（全部离开或全部接受），因此模拟器应按批次决定，而非逐条独立选择。

  - 让LLM输出每个选项被选中的概率（而非直接选一个）能显著提升预测用户答案的准确性，比固定答案比率基线更好。可用于对agent澄清问题的优先级排序：跳过最低四分之一的问题仍能保留91%（开发者）/85%（一般用户）的差异化回答。

  - 评估对话式推荐或agent澄清策略时，应报告两个无需模型的基线：first-option rule（总是选第一项）和fixed answer rates，否则LLM模拟器的“智能”可能只是过拟合首选项偏差。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：LLM agent在请求不明确时会主动提出澄清问题，常以多项选择菜单呈现，并把自己偏好的选项放在首位甚至标记为推荐。这究竟是“询问”还是“确认”？用户如何回答，以及LLM用户模拟器能否真实复现，决定了对话式agent离线评估的可信度。

**方法关键点**：从两个公开对话日志SWE-chat和Agent Arena中提取21,289个澄清问题，覆盖超过3000名真实用户，区分开发者（使用编程agent）和一般用户。随后将同样的问题交给三个Claude模型进行用户模拟，对比真实用户与模拟用户的答案分布，并让模型预测选项概率。

**关键结果数字**：真实开发者59%直接选第一个选项，31%回答其他内容，10%不回答；一般用户对应比例为33%、46%、21%。模拟用户的最大偏差是几乎不离开菜单：三个Claude模型离开菜单的比例最多4%，而人类为17%（开发者）和34%（一般用户），这解释了模拟用户选择首选项的过高比例。在菜单内选择时，Claude Opus 5.6选第一项的概率与人类接近。当agent一次问多个问题时，人类倾向整体决策——要么全部离开，要么全部接受菜单。让Opus输出概率分布而非直接选择，其预测人类选项的能力优于固定答案比率基线。利用该概率对agent的澄清问题排序，跳过最低四分之一的问题可保留91%（开发者）和85%（一般用户）的差异化回答。

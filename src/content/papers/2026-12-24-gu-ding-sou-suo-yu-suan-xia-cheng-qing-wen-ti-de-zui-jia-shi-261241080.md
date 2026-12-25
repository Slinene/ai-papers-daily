---
title: Clarification Timing under a Fixed Search Budget
title_zh: 固定搜索预算下澄清问题的最佳时机
authors:
- Zhimei Chen
- Mu Chen
affiliations:
- Independent Researcher, China
- Mohamed bin Zayed University of Artificial Intelligence, United Arab Emirates
arxiv_id: '2612.41080'
url: https://arxiv.org/abs/2612.41080
pdf_url: https://arxiv.org/pdf/2612.41080
published: '2026-12-24'
collected: '2026-12-25'
category: Agent
direction: Agentic搜索澄清时机与预算
tags:
- Clarifying Questions
- Deep Search Agents
- Search Budget
- Query Ambiguity
- Evaluation Protocol
- Value of Information
one_liner: Onset协议揭示固定搜索预算下先澄清后搜索更优，后置澄清损失证据
practical_value: '- 在预算受限的搜索/导购 Agent 中，若请求有多个可能意图，优先在首轮搜索前发一个低成本 yes/no 澄清；搜索只能揭示语料可检索性，不会校准用户主观意图，先搜索会消耗同一预算，导致后续证据不足。

  - 借鉴 Onset 的消融思路：固定搜索预算、用 oracle answerer + hidden intent + 静态 snippet 集，把“何时澄清”从模型能力、问题写法、搜索次数中解耦；评估
  agentic search 融合用户交互时，可对交互时机独立 A/B 和效果量化。

  - 预算较少（如 4 次搜索）时，ask-first 比 ask-after 明显受益，因此工程上不要默认“先探索再问”；预算充裕（如 8 次搜索或免费提问）时差异不显著，可把澄清挪到更自然的位置，甚至对多候选意图（>=4
  readings）后置提问可能更好。

  - 对电商导购/对话推荐：当用户 query 歧义高、商品库证据分布不均，先澄清偏好/属性（如价格区间、类目）能避免无效检索，节省 API 调用与延迟；如果没有明确的检索预算约束，则可等收集线索后再追问更具体问题。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：Deep search agent 需要在固定搜索预算内决定何时向用户澄清歧义请求。搜索针对语料库，不能揭示用户主观意图，而探索式搜索会消耗后续找证据的预算；现有端到端评测中澄清时机与模型、问题、搜索次数混杂。

**方法关键点**：Onset 协议把单个 yes/no 澄清问题沿固定搜索预算移动，固定其他因素；用 792 个真实歧义问题、静态真实网页片段、预设 oracle answerer 和 hidden intent 精确评估；无语言模型和人类参与，刻画“何时问”的独立效应。

**关键结果数字**：四搜索预算下，先澄清把成功率从 0.283 提升到 0.446；三次搜索后澄清损失 0.016，全部来自证据丢失。免费问题+均匀先验下，八搜索时损失不可检测；探索性分组显示对 >=4 个解读的问题，后置澄清反而更好。

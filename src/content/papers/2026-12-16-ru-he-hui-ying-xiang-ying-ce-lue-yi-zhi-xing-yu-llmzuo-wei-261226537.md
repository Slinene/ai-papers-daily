---
title: 'Knowing How to Respond: Response-Strategy Alignment and LLM-as-a-Judge Reliability'
title_zh: 如何回应：响应策略一致性与LLM作为评判者的可靠性
authors:
- David van Kuijk
- Albert Gatt
- Pinar Yolum
affiliations:
- Utrecht University
arxiv_id: '2612.26537'
url: https://arxiv.org/abs/2612.26537
pdf_url: https://arxiv.org/pdf/2612.26537
published: '2026-12-16'
collected: '2026-12-17'
category: Eval
direction: LLM-as-a-Judge 可靠性评估
tags:
- LLM-as-a-Judge
- Response Strategy
- Conversational AI
- Human Agreement
- Evaluation
- Conditional Responses
one_liner: 揭示LLM法官在对话响应策略标注上与人类差异巨大，难以可靠审计
practical_value: '- 在电商导购 / 客服 Agent 中，不要仅用 LLM 法官审计“是否该反问澄清 vs 直接推荐”；人类与 LLM 在非直接策略上差异极大（46.8%
  vs 5–8%），需要保留人工抽检或专门分类器。

  - 条件回答（如“如果预算在X以内，推荐Y”）最容易被 LLM 法官误判为直接回答；如需评估策略分布，应单独设计条件回答的判定规则或 few-shot 示例。

  - LLM 法官的 confidence 只能预测 LLM 之间的一致，不能预测与人类的一致；不要用高置信度样本代替人类标注当作 gold set。

  - 对欠指定用户请求（缺少品类/预算/规格等），非直接策略与更高质量相关；可在 Agent 中实施前置澄清 / 缺参收集策略，而不是默认直接生成推荐。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：对话助手需要根据用户请求的清晰度与完整度选择直接回答、澄清、收集信息、条件回答或拒绝等策略，但大规模审计常依赖 LLM 法官，其是否可靠未被充分验证。

**方法关键点**：用 536 条 Chatbot Arena 对话，由多个 LLM 法官标注，其中 112 条同时由人类评分；比较响应策略标注一致性、直接/非直接判断差异、条件回答识别，并分析法官置信度。

**结果**：即使经过 LLM 法官一致性过滤，人类对响应类型的一致性仍很低（α=0.16–0.29）；人类将 46.8% 的回答标为非直接，而 LLM 法官仅标 5–8%；差异主要集中在条件回答，LLM 法官几乎总将其标为直接。助手在需要非直接策略时也常直接回答。LLM 标注显示不匹配集中于欠指定查询，但人类标注不支持该结论；对欠指定查询，非直接回答与更高质量相关，而对明确请求无此优势。

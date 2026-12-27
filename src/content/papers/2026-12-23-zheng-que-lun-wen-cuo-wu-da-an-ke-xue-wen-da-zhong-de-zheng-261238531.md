---
title: 'Right Paper, Wrong Answer: Evidence Use and Computational Intelligence in
  Scientific Question Answering'
title_zh: 正确论文，错误答案：科学问答中的证据使用与计算智能
authors:
- Vanessander De Matos Muinge
- Ufuk Tanrıverdi
- Maula Ahmad Syakur
affiliations:
- Dept. of Artificial Intelligence and Data Engineering, Hacettepe University
- Dept. of Computer Engineering, Hacettepe University
arxiv_id: '2612.38531'
url: https://arxiv.org/abs/2612.38531
pdf_url: https://arxiv.org/pdf/2612.38531
published: '2026-12-23'
collected: '2026-12-27'
category: RAG
direction: RAG 证据利用与失效分析
tags:
- RAG
- Scientific Question Answering
- Evidence Use
- Computational Intelligence
- LoRA
- Fuzzy Aggregation
one_liner: 检索增强科学问答中证据已在 prompt 仍被用错；提交系统靠融合检索与页序排序得分64.76，CI方法均无确认增益
practical_value: '- 在 RAG 产品链路中，不仅关注召回是否命中，还要加“证据使用”检查：把回答必须引用具体 span/证据 ID 作为强约束，避免模型拿到正确
  chunk 后仍按上下文误归因（论文中 accelerator paper 和 safety paper 混淆）。

  - 检索融合策略可参考：keyword + semantic 双路召回，并对命名实体的“信任”加一层验证——只有检索结果确认时，才让模型采信 named paper；适合商品别名/品牌词等易混淆
  query。

  - 保持 passages 的原始页面/时间顺序输入，能保留文档内部上下文，减少重排导致的事实错位；这比无脑按相似度排序更稳妥。

  - CI/LoRA 消融的教训：置信度/自我确信选证据不可靠，可能奖励“流利地复制错误证据”；在域内微调时，如果训练答案格式单一，adapter 会复制格式而非推理，需设计反例和格式扰动。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：RAG 系统常检索到正确论文但仍答错。两项审计发现大多数错误答案所需证据已在 prompt 中（如 89 个 DONES 问题中 25/34），因此把问题定位为证据使用而非证据搜索。所有参赛队使用相同模型 Olmo-3.1-32B-Instruct，单 H100，1 小时处理 50 道隐藏题。

**方法关键点**：提交系统融合关键词与语义搜索；仅在搜索确认时才信任指定论文；保留 passages 按页面顺序输入；使用挑战赛提供的短 starter prompt；不做复杂生成。后续在同一任务上测试计算智能（CI）方法：模糊聚合、基于自我确信的选取、Choquet 积分、遗传算法、LoRA。

**关键结果**：提交系统在公开测试集得 64.76，进入最终排名前 20。CI 方法均无确认增益，各自违反可测量假设：decider 在答案重新排序后会改变选择；置信度奖励流利复制错误证据；检索提升空间很小；LoRA 适配器只是复制训练答案的形式。论文逐一报告假设与验证方式。

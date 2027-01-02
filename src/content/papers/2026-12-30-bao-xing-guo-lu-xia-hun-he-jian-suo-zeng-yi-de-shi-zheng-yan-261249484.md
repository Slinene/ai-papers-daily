---
title: An Empirical Study of Hybrid Retrieval Gains under Conformal Filtering
title_zh: 保形过滤下混合检索增益的实证研究
authors:
- Muhammad Aimal Rehman Chi-Kuang Yeh
affiliations:
- Georgia State University
arxiv_id: '2612.49484'
url: https://arxiv.org/abs/2612.49484
pdf_url: https://arxiv.org/pdf/2612.49484
published: '2026-12-30'
collected: '2027-01-02'
category: RAG
direction: RAG 评估 · 混合检索与保形过滤
tags:
- hybrid retrieval
- conformal prediction
- RAG
- selective QA
- BM25
- evaluation
one_liner: 揭示混合检索在保形过滤后的真实增益变化，过滤可逆转部分优势
practical_value: '- 评估 RAG 系统时，别只看生成前的检索指标：需要把生成器初始弃权和 conformal filter 后续抑制分开统计，否则可能高估检索方法的用户实际可用答案。

  - 混合检索并不总是优于纯稠密或 BM25：在严格事实性控制下，BM25 成本低且竞争力强，可作为低成本基线优先测试。

  - 若使用 conformal filter 做选择性问答，注意校准集划分会影响排名结论：工程实现中应固定校准策略并报告敏感性，避免因数据划分导致错误技术选型。

  - 在电商商品问答/客服 RAG 场景中，可复用“答案通过生成和过滤全链路追踪”的方法，定位检索优势是在哪一步被稀释或反转。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：混合检索（hybrid retrieval）通常能比纯稠密检索（dense retrieval）让语言模型生成更多答案，但在经过 conformal filter 做事实性控制后，用户能实际获得的答案可能被大量扣留，因此需要研究检索增益在过滤后的真实留存情况。

**方法关键点**：在 RAG 流程中分离两类不回答：生成器因证据不足的初始弃权（initial abstentions）和生成后因校准分数不达标被 conformal filter 抑制的答案；在不同 QA 基准上对比 dense 与 hybrid 检索，追踪每个答案从生成到过滤的全过程。

**关键结果**：在 300 个 NewsQA 问题上，混合检索比稠密检索多生成 36 个答案，但经过过滤器后用户反而少收到 13 个答案，过滤器从混合系统比稠密系统多扣留 49 个答案。混合检索总体上仍保持答案率优势，但在最严格的事实性目标下差距缩小。在 NewsQA 更大检索深度下，过滤移除足够多混合答案导致排名反转；该反转对校准集划分敏感。用 Claude 做探索性复现时保留了总体优势但没有复现反转。BM25 始终具有竞争力。

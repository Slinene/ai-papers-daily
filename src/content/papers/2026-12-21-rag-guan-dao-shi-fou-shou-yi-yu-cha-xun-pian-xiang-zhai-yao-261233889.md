---
title: Do RAG pipelines benefit from query-biased snippets?
title_zh: RAG 管道是否受益于查询偏向摘要片段？
authors:
- Jonathan J. Ross
- Bevan Koopman
- Guido Zuccon
affiliations:
- The University of Queensland
- CSIRO
arxiv_id: '2612.33889'
url: https://arxiv.org/abs/2612.33889
pdf_url: https://arxiv.org/pdf/2612.33889
published: '2026-12-21'
collected: '2026-12-22'
category: RAG
direction: RAG 检索结果表示优化
tags:
- RAG
- query-biased snippets
- LLM
- latency
- retrieval
- summarization
one_liner: 在 KILT-NQ/TriviaQA 上发现查询偏向片段不提升 RAG 准确率，预计算摘要可保留大部分精度并大幅降延迟
practical_value: '- 生产 RAG 若用 query-biased snippets 替换全文，准确率通常下降；除非上下文窗口有限，否则优先保留原始文档。

  - 对商品/广告等结构化内容，可离线预生成 query-independent 摘要或语义表示，缓存后在线拼接，在几乎不损失精度的情况下把 latency 降到约三分之一。

  - 避免 query-time 现生成 abstractive snippets：额外 LLM 推理开销可能抵消延迟收益，尤其 QPS 较高时会更明显。

  - 检索系统面向 LLM 与面向人不同，可考虑直接为生成器设计文档表示（如摘要、Semantic ID、压缩索引），而非沿用 SERP 式片段。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

## 动机
RAG 沿用了大量面向人类搜索的设计选择，query-biased snippets 便是其一：让用户在不打开全文的情况下判断相关性。但 LLM 作为生成器本身能读全文，标准 RAG 却只给它 snippet，这种迁移是否合理并不清楚。

## 方法关键点
在 KILT-NQ 和 KILT-TriviaQA 上，用三种生成 LLM 测试：将 top-5 维基百科页面分别替换为 extractive snippets（BM25、cross-encoder 抽取）和 abstractive snippets（LLM 生成），并与原始文档以及可预计算的 query-independent 表示（如 LLM 生成摘要）对比答案准确率与查询时延。

## 关键结果
没有任何 snippet 方法稳定优于原始文档：extractive snippets 虽能把查询时延降低 75% 以上，但准确率大幅下降；abstractive snippets 准确率与原文相当，但 query-time 生成摘要带来的额外时延超过了节省的部分。而预计算的 query-independent 摘要能在约三分之一原文时延下保留大部分准确率。结论：在标准 RAG 中，query-biased snippets 更多是人类检索的产物，仅在页面必须大幅缩短时对生成器才有必要。

---
title: 'Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context
  and Beyond'
title_zh: 大规模文档关系研究：超链接与检索图混合提升长上下文训练
authors:
- Hamed Bonab
- Sanket Lokegaonkar
- Colin Lockard
- Nasser Zalmout
- Besnik Fetahu
- Jianshu Chen
- Binxuan Huang
- Qingyu Yin
- Bing Yin
affiliations:
- Amazon Stores Foundational AI
arxiv_id: '2612.44256'
url: https://arxiv.org/abs/2612.44256
pdf_url: https://arxiv.org/pdf/2612.44256
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: 长上下文训练数据 · 文档关系图构建
tags:
- Long-Context
- Document Graph
- Hyperlinks
- Dense Retrieval
- Data Annealing
- Edge Scoring
one_liner: 在593M文档图上证明混合超链接与稠密检索关系最能提升128K长上下文模型性能
practical_value: '- 构建商品/内容文档的长上下文训练序列时，不要只用稠密检索（容易抽到近重复文档），也不要只用超链接/共现关系；两者混合并用能获得更全面的跨文档依赖信号。

  - 用 LLM 作为 judge 对文档对进行标注，除相关性外还要评估信息互补性和重叠度；训练一个 edge scorer 可在语料规模下过滤高重叠检索对，将冗余从37%降到14%。

  - 多文档拼接时采用路径排序（path ordering）而不是随机或简单堆叠，能显著提升模型对跨文档上下文的利用效率。

  - 在电商场景中，商品详情页、用户问答、评论、类目描述等存在超链接和检索关系，可按此方法构建混合图，用于长上下文模型微调以提升商品理解、推荐解释和购物问答。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：长上下文语言模型需要在相关文档序列上训练，但预训练语料以短文档为主，常规 bin-packing 无跨文档注意力信号。已有工作单独使用超链接或稠密检索构建文档关系，其相对价值在大规模下尚不清楚。

**方法**：构建 WebGraph，包含593M 质量过滤去重的网页文档和8.7B 语料内超链接，并与同一文档集上的稠密检索图对比。设计 LLM judge 和 overlap-aware rubric 对文档对进行标注，评估语义相关性、信息互补性和重叠度。为在语料规模下区分相关性和新增信息量，基于 judge 标签训练一个 edge scorer。在128K 退火实验中比较单一关系与混合关系，以及不同文档排序方式。

**结果**：超链接大部分是语义相关的，但只有约一半提供真正互补的上下文；检索邻居相关但常为近重复，top-3 对中37%被判高重叠，使用 edge scorer 后降至14%。128K 退火实验表明，混合两种关系类型带来最广泛增益：采用路径排序时，混合图在 RAG、ICL、RULER 三项指标上比最佳单一来源提升1.2–4.7点；在两种排序下，混合图使 MMLU 相对未拼接基线提升5.5–7.1点，而任一单一来源最多提升2.4点。

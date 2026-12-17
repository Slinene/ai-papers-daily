---
title: 'BlitzRank++ with Decision Models: Effective Reranking at Lower Cost'
title_zh: BlitzRank++ 与决策模型：更低成本的高效重排
authors:
- Sahel Sharifymoghaddam
- Jimmy Lin
affiliations:
- University of Waterloo
arxiv_id: '2612.22833'
url: https://arxiv.org/abs/2612.22833
pdf_url: https://arxiv.org/pdf/2612.22833
published: '2026-12-14'
collected: '2026-12-17'
category: RecSys
direction: 决策模型重排与并行调度优化
tags:
- Decision Models
- Reranking
- BlitzRank++
- Graded Scoring
- Cost Efficiency
- nDCG@10
one_liner: 决策模型配 BlitzRank++，以更低 API 成本取得更强重排效果
practical_value: '- 搜索/广告精排后重排可以先用决策模型 API（Jev、pplx-decider、Gemini Decision 等）替代商业
  pointwise reranker（Cohere/Voyage），成本约打对折且 nDCG 不降；pplx-decider 是性价比最高的候选项。

  - Prompt 优先用共享上下文的 graded scoring（GS），窗口 10 个候选效果最好，窗口 20 成本更优；避免 yes/no 和 setwise，pairwise
  效果接近但 token 成本高很多；候选文本截断到 1024 cl100k tokens。

  - 调度实现可借鉴 BlitzRank++：把初始固定窗口比较并行发出，减少依赖链深度；用分数差 gap 和 cycle-breaking margin τ 解冲突环，τ
  可设为候选分数波动的 σ/2，既能提分又不过度拆散平局。

  - 选型不要只看 nDCG，用 ΔnDCG/cost 做成本敏感选择：先过滤显著不差的配置（0.5 点内），再选单位成本的增益最大者。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
重排是检索第二段，listwise 方法需要把候选子集多次送入模型，窗口重叠会重复文本、增加 token 成本，依赖关系还会拉长 latency。决策模型直接返回概率而非生成文本，天然适合 low-cost reranking，但 prompt 设计与多轮比较调度缺少系统对比。

**方法关键点**
- 用 BlitzRank++ 调度决策模型：并行发出初始窗口比较，后续自适应比较；利用数值分数差构建路径强度，在冲突环中用模型特定 margin τ 决定是否断开边，保留接近平局。
- 比较 4 种 prompt：graded scoring/GS（0-3 分级期望分）、yes/no/YN、pairwise choice/PC、setwise choice/SC；窗口 w∈{1,10,20,50}，并区分共享上下文与隔离打分。
- 数据集：TREC DL19-23、BEIR、BRIGHT、Mr. TyDi 共 24 数据集 3381 queries，BM25 top100 候选，评测 nDCG@10、API cost、latency。

**关键结果**
- 最便宜的决策模型 pplx-decider 四基准平均 nDCG@10 为 54.4，比 Cohere Rerank 5 Pro（52.6）高 1.8 点，比 Voyage rerank-3（53.8）高 0.6 点，成本仅为二者 59% 和 52%。
- 所有决策模型中，GS 在所有共同窗口下优于 YN 和 SC；共享上下文 GS 整体优于隔离打分；GS10 效果最好，GS20 成本更优。
- 相对原始 cycle policy，margin τ 带来 0.2-0.5 点提升，超过决策模型 5 次运行的 SD（0-0.1）；决策模型比生成式 listwise 平均更高效，但 latency 仍不如 hosted pointwise。

**最值得记住的一句话**
零微调决策模型 + 共享上下文 graded scoring + BlitzRank++ 调度，是以一半 API 成本获得更强重排结果的实用组合。

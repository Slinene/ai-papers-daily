---
title: 'Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music
  Search'
title_zh: 当品味遇见意图：Apple Music 搜索的相关性门控个性化
authors:
- Vishalaksh Aggarwal
- Suriya Venkatesan
- Jagan Varadarajan
- Nick Tucey
- Santosh Shankar
affiliations:
- Apple
arxiv_id: '2612.26242'
url: https://arxiv.org/abs/2612.26242
pdf_url: https://arxiv.org/pdf/2612.26242
published: '2026-12-16'
collected: '2026-12-17'
category: RecSys
direction: 个性化搜索重排 · 相关性门控
tags:
- Personalization
- Search
- Relevance Gating
- User Embedding
- Online A-B
- Music Search
one_liner: 用相关性门控将个性化限制在查询相关项，搭配均值池化用户向量，线上整体转化+0.26%、受影响会话+0.56%
practical_value: '- 相关性门控公式可直接迁移到电商搜索：把个性化分数乘在由文本匹配分和流行度构造的 gate 上，只在相关候选内生效；可设置强匹配完全放开、中等匹配按热度缩放、低相关直接抑制，防止用户历史偏好覆盖
  query 意图。

  - 用户 embedding 用行为序列中物品 embedding 的 mean pooling，不需要 user tower 或额外训练，冷启动回退 cohort；对物品量大的电商/推荐系统，可低成本上线个性化，并复用已有物品
  embedding。

  - 双信号个性化设计值得借鉴：发现信号（taste similarity）与历史匹配信号（playcount sigmoid）组合，既能推新又不被单一高频物品主导，电商中可对应「相似商品发现」和「复购/历史交互」双信号。

  - 工程上两阶段：全量召回用轻量线性 boost，短名单用 gate rerank，P95 只增约 20ms；评估时同时看整体与 affected sessions
  两个指标，能更清晰量化个性化实际影响。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**

Apple Music 搜索查询通常短且歧义：例如“red”可能指 Taylor Swift 的专辑、艺人 girl in red，或标题含 red 的歌曲。倒排索引能处理导航型查询，却无法把用户 taste 与期望结果关联。个性化面临的约束包括短查询、异构实体、冷启动、过滤气泡风险，以及严格的 P95 延迟预算。

**方法关键点**

- 用 bi-encoder 将 query/item 投影到 128 维余弦空间；item tower 融合 frozen BERT 文本、音频 timbre、统计信号，仅训练投影和融合头，BERT 冻结以便缓存。训练采用匿名 query-document 正样本，负样本混合搜索日志与 catalog，避免流行度偏差，用 pairwise hinge loss。
- 用户 embedding 取最近时间窗口历史物品 embedding 的 mean pooling，无用户塔、无额外训练。
- 相关性门控 scoring：`sfinal = srank + γ * spers`。γ 由 base ranker 的文本匹配分 t 和流行度 ρ 构成分段函数：强匹配 γ=1；中等匹配有热度 γ=ρt、无热度 γ=ϵ；低匹配 γ=0，抑制过滤气泡。
- `spers` 双信号：发现项 f(c) 基于 cosine similarity 指数增长，不依赖 playcount；历史匹配 g(n)=srank * sigmoid(playcount)，从小增加到饱和，避免单一曲目主导。
- 冷启动回退 storefront；两阶段：线性 boost 召回 + gated rerank，P95 约 +20ms。

**关键实验**

在美国 storefront 进行 14 天在线 A/B，三组 20% 流量。最优臂整体转化 +0.259%，受影响会话 +0.565%；平均 tap position 下降 -0.606% 整体、-1.60% 受影响，用户更快到达目标。用户输入 query 的 affected lift 约为 typeahead 完成 query 的 3 倍，说明意图越模糊越受益。该机制已上线全球。

**一句话**

相关性门控让个性化只放大相关候选，结构性避免 taste 覆盖 query intent。

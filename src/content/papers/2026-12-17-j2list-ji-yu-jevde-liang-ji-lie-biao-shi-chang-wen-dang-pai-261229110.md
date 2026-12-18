---
title: 'J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking'
title_zh: J2List：基于JEV的两级列表式长文档重排打分
authors:
- Minghan Li
- Eric Gaussier
affiliations:
- Soochow University
- Univ. Grenoble Alpes
- CNRS
- Grenoble INP
- LIG
arxiv_id: '2612.29110'
url: https://arxiv.org/abs/2612.29110
pdf_url: https://arxiv.org/pdf/2612.29110
published: '2026-12-17'
collected: '2026-12-18'
category: RecSys
direction: LLM listwise 长文档重排与证据选择
tags:
- long-document reranking
- listwise scoring
- evidence selection
- expected relevance
- JEV
- LLM reranker
one_liner: 复用同一JEV评估器做内层证据选择与外层列表式文档比较，训练无关且大幅降本增效
practical_value: '- 长商品描述、评价或文章场景可采用两级 listwise：内层从正文中按 ER 选取关键证据块，外层在候选集窗口内比较文档，复用同一个
  LLM judge，不需要额外训练选择器。

  - 用预期相关度 ER 替代 argmax/yes-no 硬标签，保留四档概率分布，外层排序质量明显更好；在 LLM-as-a-judge 中可改造 prompt
  输出分级概率或 logit。

  - 内层把多个块放在同一个请求里 listwise 打分，可减少约 97% 请求和 57% tokens，适合线上 LLM reranker 降本；内层分数不传给外层，只传选中的原文片段，避免泄露。

  - 外层滑动窗口 listwise 从尾部到头一遍覆盖所有候选：100 个候选只需约 3 轮请求，每个请求 50 个文档视图，适合大候选池的 LLM 重排。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

动机：长文档检索中相关证据往往只出现在少数段落，直接全文比较昂贵，独立对每个块打分又会导致大量 API 请求。需要同时解决“选哪些证据”和“怎么比较文档”两个决策。

方法关键点：
- 复用 JEV 决策模型，对每个 item 返回四档 relevance 概率，用 expected relevance ER = 1/3 ∑_{g=1}^{3} g p_g 作为排序分。
- 内层 listwise 块打分：正文截断 4096 tokens，用 CogLTX 风格动态规划切成 ≤63 token 的块；一次请求曝光该文档所有块，每个块一个 Score question，按 ER 选 top-6 证据块并在 384 token 预算内恢复原文顺序。
- 外层 listwise 文档重排：每个候选只携带标题和选中证据块，不携带内层分数；窗口宽度 50、stride 25，从尾部向头部滑动一遍；每个窗口共享同一 listwise context，按 ER 稳定排序并更新候选位置。
- 全程无需微调，JEV 同模型两级复用。

关键结果：
- TREC DL19 / DL23 document ranking：J2List 取得 nDCG@10 0.759 / 0.481，MAP 0.312 / 0.164，超过 EviRerank 及各类直接打分或块选择基线。
- 内层 listwise 相对逐块打分减少请求 97.4%（DL19）/98.1%（DL23），输入 tokens 减少 57.3%/58.1%，效果持平或略高。
- 消融显示外层 listwise 是主要收益来源（DL19 0.708→0.759）；用 ER 优于 MLG，尤其外层显著；证据从 3 块增至 6 块带来提升。

最值得记住：同一评估模型在两级都用 listwise，内层只选证据、不传分数，外层用保留概率分布的 ER 做文档比较，是这类方法的核心设计。

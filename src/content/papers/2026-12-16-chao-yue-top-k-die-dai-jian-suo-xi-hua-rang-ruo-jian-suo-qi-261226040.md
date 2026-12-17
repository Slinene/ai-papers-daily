---
title: 'Beyond the Top-K: Iterative Retrieval Refinement Lets a Weak Retriever Identify
  Products'
title_zh: 超越 Top-K：迭代检索细化让弱检索器识别商品
authors:
- Siqi Du
- Zhiyuan Peng
- Yuwen Zhang
- Wen Shi
- Guanchu Wu
- Bing Xue
affiliations:
- Harvard University
- Santa Clara University
- Stanford University
- Harvard Medical School
- University of California, Los Angeles
arxiv_id: '2612.26040'
url: https://arxiv.org/abs/2612.26040
pdf_url: https://arxiv.org/pdf/2612.26040
published: '2026-12-16'
collected: '2026-12-17'
category: Multimodal
direction: 多模态检索增强 · 迭代候选细化
tags:
- Iterative Retrieval
- Vision-Language Model
- Product Recognition
- Recall Enhancement
- Hierarchical Classification
one_liner: 训练无关的迭代检索细化，让 8B VLM 搭配 CLIP 在商品识别上大幅超越单轮检索选择
practical_value: '- 可复用「粗到细层级迭代检索」：对于电商商品识别或搜索中的视觉/多模态匹配，用商品类目树先粗后细，每步让 VLM 只选择 retrieved
  items 的标签，而不是直接比较 item，能显著降低候选空间并提升弱检索器的 recall。

  - 采用 log-probability margin 保留多个候选（而非硬选 top-1），margins 在 calibration set 上联合调优，无需训练，工程实现轻量；适合快速搭建
  baseline 或对既有检索链路做增强。

  - 论文的分解结论可直接指导策略：IRR 对 retriever 覆盖差的 query 增益最大（coverage 34% 时 +26.8 点），而 retriever
  强时增益小（coverage 75% 时 +2.7 点）。因此可按 retriever 的 recall@K 决定是否启用迭代，或优先在弱召回 query 上使用。

  - 最终候选集合质量高于全局 top-K，可作为下游排序/推荐系统的候选生成模块，尤其适合大规模 catalog 下细粒度商品匹配，减少送入精排模型或 LLM
  的候选量。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：商品识别通常用 retriever 取 top-K 候选，再交给 VLM 单轮选择，准确率受限于 retriever 的 recall@K。现实商品 catalog 大且细粒度，query 图与库存图差异大，弱 retriever 容易漏掉正确商品。

**方法关键点**：提出训练无关的 Iterative Retrieval Refinement (IRR)，利用 catalog 的层级标签从粗到细迭代。每轮在当前 scope 内检索，VLM 对 retrieved items 的标签做选择，保留 log-probability margin 内的多个标签（而非只保留最可能的），这些保留标签对应的全量商品成为下一轮 scope，直到选出最终商品。margins 在 calibration data 上联合选择，不需要微调 VLM 或 retriever。

**关键结果**：用现成 8B VLM 和 CLIP retriever，在 Amazon 客户照片上 accuracy 从 28.8% 提升到 55.7%，在 RP2K 货架图上从 40.1% 提升到 50.7%。超过任何单轮选择器的 top-15 coverage 上界，也超过 32B 单轮选择器。IRR 最终 top-15 候选包含正确商品的频率高于全局 top 50（74.7% vs 51.8%）。分解显示 IRR 对被覆盖 query 最多损失 8.5 点，break-even coverage 为 77-91%，retriever 越弱增益越大。

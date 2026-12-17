---
title: Query Likelihood, Three Decades Later
title_zh: 查询似然：三十年后再审视
authors:
- Nour Jedidi
- Sahel Sharifymoghaddam
- Lingwei Gu
- Jimmy Lin
affiliations:
- University of Waterloo
- David R. Cheriton School of Computer Science
arxiv_id: '2612.25077'
url: https://arxiv.org/abs/2612.25077
pdf_url: https://arxiv.org/pdf/2612.25077
published: '2026-12-15'
collected: '2026-12-17'
category: LLM
direction: LLM 用于检索排序
tags:
- query likelihood
- language models
- information retrieval
- unsupervised ranking
- pseudo-relevance feedback
- transformer
one_liner: 用现代 transformer LM 重新估计查询似然，在相关性模型和重排任务上显著提升效果
practical_value: '- **无监督重排器**：直接使用预训练 LLM 计算 P(query|doc) 作为相关性分数，可用于电商搜索/推荐中的召回后重排，尤其适合缺乏标注数据或冷启动场景。

  - **伪相关反馈改进**：将 tQL 集成到 RM1/RM3 中，替代传统统计语言模型估计查询似然，能提升伪相关反馈质量，可用于搜索词扩展和推荐查询改写。

  - **轻量模型选择**：0.6B 参数的纯解码器 LM 即可达到显著效果，推理成本可控，适合线上部署。

  - **注意数据分布**：tQL 依赖纯 next-token 预训练，避免指令微调破坏语言建模假设；业务中若直接使用现成 LLM，需评估其对无监督估计的适用性。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：三十年前 Ponte 和 Croft 提出查询似然，将其定义为文档语言模型生成查询的概率，并作为相关性排序核心。但现代 transformer LM 出现后，这一经典方法鲜被重新评估。

**方法与关键点**：
- 提出 tQL，直接用仅做 next-token 预训练的 decoder-only transformer LM（0.6B 参数，从头训练）估计 P(Q|D)，保持无监督特性。
- 将 tQL 应用于两类经典 IR 场景：一是作为相关性语言模型（RM1/RM3）中的查询似然估计组件；二是作为独立的点态无监督重排器。
- 对比传统统计语言模型，验证现代 LM 在查询似然估计上的收益。

**关键结果**：
- tQL 显著提升了 RM1/RM3 的查询扩展质量，提高检索效果。
- 作为无监督重排器，tQL 与有监督基线相比具备竞争力，证明现代 LM 能大幅改进查询似然估计。
- 仅用 0.6B 参数即可实现显著提升，表明小规模纯 LM 已足够。

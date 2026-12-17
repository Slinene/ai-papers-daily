---
title: 'Alambic: Open Medical Rerankers'
title_zh: Alambic：开源医学重排器，小模型在 CPU 上媲美大模型
authors:
- Guillaume Béguec
- Antoine de Parthenay
- Elsa Doyen
- Mathys Rattiname-Delaffon
- Sylvain Barthelemy
affiliations:
- Gwenlake
- University of Rennes, CREM UMR6211
arxiv_id: '2612.26959'
url: https://arxiv.org/abs/2612.26959
pdf_url: https://arxiv.org/pdf/2612.26959
published: '2026-12-16'
collected: '2026-12-17'
category: RAG
direction: RAG 重排器蒸馏与小型化
tags:
- Reranker
- Distillation
- Small Models
- Biomedical RAG
- Synthetic Queries
- Ensemble
one_liner: 三个 68M/120M/310M 参数的医学重排器，通过蒸馏和合成对比查询在 CPU 上达到接近 4B 教师的效果
practical_value: '- **小型重排模型可复用**：在电商/广告搜索中，商品标题/描述的重排通常延迟敏感，可借鉴用 68M-310M 参数的小模型蒸馏线上大
  reranker，在 CPU 上部署，降低推理成本，同时保持接近大模型的效果。

  - **合成对比查询优于扩大 QA 对**：训练数据中增加人工或模板生成的对比查询（例如商品同义改写、否定查询、属性对比）比单纯增加正负样本对更有效，可显著提升小模型判别力。

  - **按查询难度选择性使用强教师**：仅对约 35% 的需要推理的查询使用更强的教师模型进行蒸馏，其余用普通教师，既可提升整体效果又控制蒸馏成本，适用于电商查询中复杂意图占比不高的场景。

  - **教师集成规律**：实验表明强教师单独使用至少与任何教师组合一样好，弱第二教师反而有害；若要做模型集成，可先计算性能差距和分数相关性预测增益，避免盲目集成。

  - **早退机制加速**：借鉴 Ettin 的早退设计，在不显著损失效果的前提下提升推理速度 22-39%，适合线上实时重排场景。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：生物医学 RAG 系统（文献搜索、临床试验匹配、指南查询）严重依赖重排步骤，但最好的生物医学重排器参数达 4~8B，需要 GPU，医院和小团队无法在本地部署。

**方法关键点**：
- 从 Qwen3-Reranker-4B 蒸馏出三个小型重排器（68M/120M/310M 参数），训练数据为 257k 个训练列表。
- 增益主要来自合成对比查询（而非更多 QA 对）、调优的训练配方，以及仅在 35% 需要推理的查询上使用更强的 8B 教师。
- 系统研究了教师集成：在 903 对开放重排器上，集成增益可由两个成员的性能差距和分数相关性预测（R²=0.80-0.89）；对蒸馏学生而言，单独使用强教师至少与任何教师组合一样好，弱第二教师有害。
- 利用早退机制，两个较大模型比同类 Ettin 重排器快 22-39%。

**关键结果**：
- 68M 模型超过所有 568M 参数以下的开放重排器；120M 模型在 HAKARI 医学排行榜上以 43.6 分超过 Qwen3-Reranker-0.6B 的 41.5 分；310M 模型保留 4B 教师 93% 的质量，并在临床试验检索上与之持平。
- 在生物医学领域外，三个模型与 Ettin 同类模型的 nDCG@10 差距不到 0.03。
- 权重以 Apache 2.0 许可发布。

---
title: 'Bool-SPLADE: Expanding the Logical Expressivity of Learned Sparse Retrieval'
title_zh: Bool-SPLADE：扩展学习稀疏检索的逻辑表达能力
authors:
- Hua Chen
- Ruoxuan Li
affiliations:
- Ant Group
- East China Normal University
arxiv_id: '2612.50164'
url: https://arxiv.org/abs/2612.50164
pdf_url: https://arxiv.org/pdf/2612.50164
published: '2026-12-31'
collected: '2027-01-01'
category: Other
direction: 学习稀疏检索 · 布尔查询结构化执行
tags:
- Learned Sparse Retrieval
- Boolean Query
- Negation
- SPLADE
- Query Parsing
- Frozen Index
one_liner: 在冻结稀疏索引上按布尔逻辑结构化执行查询，突破单点积无法表达 AND/OR/NOT 的限制
practical_value: '- 对电商搜索中带多属性约束的 query（如“带泳池且有健身房”），可直接在现有 SPLADE 类冻结索引上做 query-side
  结构化执行，无需重训模型，适合快速上线。

  - 分支 max 替代线性 sum 处理 OR 逻辑，soft conjunction 对每个要求单独打分再合并，可提升多条件匹配精度，避免“大泳池补偿缺健身房”。

  - 用纯神经网络 marginal-edge-first decoding 替代 regex 规则解析布尔查询，对用户自然语言约束的鲁棒性更强，适合线上长尾 query。

  - 索引冻结、只改 query 侧的做法，对需要频繁迭代逻辑但不想重建索引的业务（如广告关键词匹配）很有参考价值。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：学习稀疏检索（LSR）用单个点积打分，无法表达布尔逻辑。例如当唯一同时满足 k 个条件的文档向量是各单条件匹配文档的均值时，点积分数会恒等于部分匹配文档的均值，导致部分匹配永远不输于完全匹配；OR 组合下交叉匹配也无法被单点积区分。

**方法关键点**：Bool-SPLADE 在冻结编码器上做一次解析：通过 marginal-edge-first decoding 将 query 解析为要求（requirements）、替代（alternatives）和排除（exclusions）；把 parallel options 扩展成多个 branch，每个 branch 用 signed dot product 检索候选；最后对每个 requirement 单独打分并用 soft conjunction 重排。整体无需重建索引，只改 query 侧。

**关键结果**：在 LIMIT+ 上，结构化执行同一解析在全部 9 个冻结骨干（66M–8B）上提升 nDCG@10 从 0.434 到 0.475，超过 flat BIO 的 0.434；top-1 否定违规从 6.0% 降到 1.0%；极性对提升 +6.5pp。固定解析隔离实验确认两个机制：branch max 在 9/9 骨干上比线性 sum 高 +0.101；soft-conjunction 重排在 8/9 上提升三路合取（0.578→0.651）。在 4 域 X-BENCH（1.17M 文档）上，纯神经解析比 regex 高 +7.92pp，比 corpus-aligned BIO 高 +1.75pp（8/9）；在 ExcluIR-90K 上匹配或超过 BIO（.8238/.8476 vs .8239/.8468）。

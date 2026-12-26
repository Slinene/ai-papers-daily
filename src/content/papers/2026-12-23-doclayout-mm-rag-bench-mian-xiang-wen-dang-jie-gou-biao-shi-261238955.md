---
title: 'DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure
  Representation, Supporting-Evidence Retrieval, and Answer Generation'
title_zh: DocLayout-MM-RAG Bench：面向文档结构表示、证据检索与答案生成的溯源链接基准
authors:
- Andrew Brown
- Christopher Baker
- Karen Rafferty
- Barry Devereux
affiliations:
- Queen's University Belfast
arxiv_id: '2612.38955'
url: https://arxiv.org/abs/2612.38955
pdf_url: https://arxiv.org/pdf/2612.38955
published: '2026-12-23'
collected: '2026-12-26'
category: Eval
direction: RAG 文档结构溯源评估
tags:
- RAG
- document layout analysis
- evidence retrieval
- benchmark
- multimodal documents
- LLM-as-a-judge
one_liner: 发布80份报告、1,559个证据链接QA的基准，量化文档结构表示、证据检索与生成各阶段误差
practical_value: '- 在电商商品文档、说明书、合规报告等 RAG 场景中，可引入 element-level provenance 作为统一证据单元，将检索错误与生成错误分开诊断，而不是只看最终答案。

  - 检索单元构造和上下文长度对证据召回影响明显：表格、图注、分页 block 与文本块宜分别建索引，按问题类型路由；页面级 BBox-F1@0.50 已达 86-89%，但元素分类与层级恢复仍脆弱，版面解析模块不宜过度依赖单一指标。

  - LLM-as-a-judge 分数从无证据 22.19% 到检索证据 74.86-87.24%、reference oracle 92.82%，说明检索是当前生成上限的主要瓶颈；业务中可设置
  oracle 支持来估计生成器上限，用 retrieved 与 oracle 差距定位检索问题。

  - 若做面向文档的 Agent 工具或搜索摘要，应保留来源 element id 作为溯源，便于线上 trace 和重训；跨领域复用该基准的 human-refined
  layout reference 时需注意领域数据分布差异，最好自建少量标注校准。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：面向视觉结构文档的 RAG，相关证据常分散在正文、表格、图、图注和页面结构中，仅评估最终答案无法定位表示、检索、生成中的具体失败。

方法：构建 provenance-linked 基准，含 80 份报告、1,559 个证据链接 QA。对 6 种版面系统在 human-refined reference 上评估；检索比较 lexical、dense、structure-aware、multimodal、page-image 等方法；生成在无证据、检索证据、reference-support oracle 三条件下用 LLM-as-a-judge 评估。

关键结果：Page-macro BBox-F1@0.50 在 Annual Reports 为 86.0%、Professional Services Reports 为 89.3%；元素类型分类和结构深度恢复在不同条件下差异更大。证据检索受检索单元构造和上下文长度影响。LLM-as-a-judge 准确率从无证据 22.19% 提升到检索证据 74.86-87.24%，reference oracle 达 92.82%。结论是元素级溯源可作为统一证据参考，帮助诊断文档 RAG 各阶段失败。

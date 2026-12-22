---
title: 'Constella: Reducing the Cost of Dense Retrieval on a Frozen Index'
title_zh: Constella：在冻结索引上降低稠密检索成本
authors:
- Dylan Couzon
- Evgeniya Sukhodolskaya
- Kumar Shivendu
affiliations:
- Qdrant
arxiv_id: '2612.32363'
url: https://arxiv.org/abs/2612.32363
pdf_url: https://arxiv.org/pdf/2612.32363
published: '2026-12-19'
collected: '2026-12-22'
category: Other
direction: 稠密检索 · 查询编码蒸馏加速
tags:
- dense retrieval
- query encoder distillation
- lookup table
- vector search
- latency optimization
one_liner: 蒸馏两个查询编码器在冻结索引上实现 8.6× 和 19× 查询提速，分别保留 95% 和 85% 相关性
practical_value: '- 复用“冻结文档索引仅蒸馏 query encoder”的思路：升级或替换编码器时避免全量重建索引，只训练轻量查询编码器到旧向量空间，对电商商品库/内容库可显著降低迁移成本。

  - 同一索引可同时服务多个成本/质量不同的查询编码器，工程上可按 query 难度、延迟预算或流量来源路由；Zero 查找表适合高 QPS、低延迟、对相关性要求略低的流量（如搜索下拉、相似
  query 缓存）。

  - 评估便宜编码器是否“够用”不要只看相关性：需要用 judged queries 在现有索引上测试相关性阈值，并计时完整请求（编码 + 搜索），否则搜索阶段因低质向量可能需要更宽图搜索，吃掉部分编码收益。

  - 如果业务用到 binary-quantized index，查找表方案有 19× 查询编码+搜索加速，可作为高并发或缓存场景的候选。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：替换 embedding model 通常需要重新编码整个语料库，成本高；但查询编码器每次未缓存请求都运行，单独替换它可以降低重复推理成本，同时保持文档索引不变。

方法关键点：以 Stella 400M 教师模型生成查询向量，训练两个学生编码器到同一向量空间。Nano 使用更小的 transformer；Zero 从可学习查找表直接生成稠密查询向量，无需运行神经网络。学生输出与教师同空间，因此可直接搜索已有索引。在 binary-quantized 索引上评估。

关键结果：在 1M MS MARCO passages 上，Stella 查询编码+搜索中位延迟 21.3ms；Zero 1.1ms，19× 加速，保留 85% 相关性；Nano 2.5ms，8.6× 加速，保留 95%。同负载匹配测试中，Zero 相关性比 BM25 高 24.5%，中位延迟只多 0.45ms。方法用 judged queries 判断便宜编码器是否足够，并计时完整请求来验证实际节省。

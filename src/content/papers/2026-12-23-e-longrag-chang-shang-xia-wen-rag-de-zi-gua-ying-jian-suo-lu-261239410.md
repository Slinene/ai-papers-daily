---
title: 'E-LongRAG: Adaptive Post-Retrieval Filtering for Efficient Long-Context Retrieval-Augmented
  Generation'
title_zh: E-LongRAG：长上下文 RAG 的自适应检索后过滤
authors:
- Pranav Vinodh
affiliations:
- National Institute of Technology Karnataka (NITK), Surathkal, India
arxiv_id: '2612.39410'
url: https://arxiv.org/abs/2612.39410
pdf_url: https://arxiv.org/pdf/2612.39410
published: '2026-12-23'
collected: '2026-12-24'
category: RAG
direction: RAG 长上下文检索后过滤
tags:
- RAG
- Post-Retrieval Filtering
- Cross-Encoder
- Query-Adaptive Threshold
- Long-Context
- Efficiency
one_liner: 用检索后过滤管线分离粗检索与 prompt 构建，以自适应阈值裁剪长 chunk，降 prompt 长度与延迟且提升 F1
practical_value: '- 可以借鉴「粗检索 + 轻量交叉编码器过滤」的两级架构：召回阶段保留长 chunk 或完整商品/规则文档，不直接作为 prompt；生成前用
  22M 级 MiniLM 对切分后的段落重打分，按 query 自适应阈值裁剪，避免把噪音塞给 LLM，显著降低电商 RAG 的 token 成本和首字延迟。

  - 检索融合用 RRF 混合 dense pooled 与 BM25，再对段落级做精排，适合多跳证据如商品属性、活动规则、用户评价跨段落匹配；业务中若常有「比较型
  / 条件型」query，可比固定 top-k 召回更稳。

  - 自适应阈值 τ(q)=max(τ_min, μ_s-ασ_s) 的思路可迁移：不同 query 的相关性分布差异大（例如品牌词 vs 长尾问题），固定分数或
  top-k 容易误杀或保留过多噪声；按分布均值和标准差动态定阈值更鲁棒，可结合工程上的 cascade 预剪枝进一步降延迟。

  - 工程上采用 cosine 去重 + 可选 50% 级联预剪枝，适合 Agent 调用长知识库或客服多文档场景；先粗后精、逐步缩减候选集，能减少 cross-encoder
  计算量，整体延迟可稳定下降，适合线上实时服务。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：RAG 在保留多文档上下文与控制推理成本之间面临权衡。短段落（100-300 tokens）会割裂多跳证据；LongRAG 使用约 4000-token 长 chunk 提升召回，但带来长 prompt、高 pre-fill 延迟、位置敏感性和 distractor noise。

**方法关键点**：E-LongRAG 将粗检索与 prompt 构建解耦。检索阶段用多段落池化 dense 索引与 BM25 做 Reciprocal Rank Fusion（RRF）融合，召回长 chunk；然后把 chunk 切分为段落，用 22M 参数 MiniLM cross-encoder 打分；再用 query 自适应阈值 τ(q) = max(τ_min, μ_s - ασ_s) 过滤，并做 cosine 去重；可选 50% cascade 预剪枝进一步压缩候选。

**关键结果**：在 200 条 HotpotQA 验证集上，配合 Qwen2.5-1.5B-Instruct，E-LongRAG 将 prompt 长度减少 70%，端到端 GPU 延迟降低 1.8 倍，Exact Match 保持 46.0%，Answer Token F1 从 25.0% 提高到 34.0%。在 8000-token haystack 测试中，五个深度位置上的准确率保持稳定，运行速度提升 2.95 倍；50% 预剪枝使 prompt 长度减少 81%，cross-encoder 延迟降低 30%。

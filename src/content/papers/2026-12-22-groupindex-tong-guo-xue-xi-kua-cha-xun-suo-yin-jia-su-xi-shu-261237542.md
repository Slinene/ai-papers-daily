---
title: 'GroupIndex: Accelerating Sparse Attention via Learned Cross-Query Indexing'
title_zh: GroupIndex：通过学习跨查询索引加速稀疏注意力
authors:
- Hong Liu
- Junhan Shi
- Lin Niu
- Yi Su
- Yuan Cheng
- Guanghua Yu
- Jianchen Zhu
affiliations:
- Tencent
arxiv_id: '2612.37542'
url: https://arxiv.org/abs/2612.37542
pdf_url: https://arxiv.org/pdf/2612.37542
published: '2026-12-22'
collected: '2026-12-23'
category: LLM
direction: 稀疏注意力索引加速 · 跨查询共享索引
tags:
- Sparse Attention
- Long Context
- Indexer Acceleration
- Query Grouping
- Learned Surrogate
- Inference Optimization
one_liner: 学习一个能覆盖组内多查询选择并集的代理索引器，将长上下文稀疏注意力索引加速最高15.7倍
practical_value: '- 长历史/Agent 场景如果使用 DeepSeek-V4-Flash 等 CSA 稀疏注意力，GroupIndex 可作为
  sidecar 部署：不改主模型、参数仅 0.095%，离线用 native indexer 选择标签训练约 37 H20 GPU-hours；1M token
  prefill 端到端 1.92×，可作为长 prompt 线上降本的现成方案。

  - 多 query/多兴趣候选召回中，不要用 mean pooling 聚合多个 query 向量；可借鉴其联合学习 head-wise 聚合权重与打分投影，以
  group 内 top-k union 为正标签、hard negative mining 训练 BCE，让单个代理向量覆盖组内更多长尾关键项。

  - 分层/多阶段系统可用硬件感知预算分配：给不同层或不同检索阶段设置各自覆盖率下限，按实测 GPU kernel latency 选择 (group width,
  budget)，而不是统一 FLOPs 或统一预算；这在多阶段推荐/粗排-精排中也能把层间异构直接转为延迟收益。'
score: 9
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Long-context LLM 的 prefill 中，DeepSeek Sparse Attention (DSA) / DeepSeek-V4-Flash 的 CSA 把 attention 从 O(T²) 降到 O(Tk)，但 lightweight indexer 仍需对每个 query 扫描全 prefix，成为 1M token 时约 63% 的 prefill FLOPs。跨层/头复用受固定层数/头数限制，key 块过滤损失粒度；跨相邻 query 共享扫描没有固定上限，但 PIVOT 的 mean-pooled surrogate 在组宽增大时掉点。论文指出这是表示问题而非容量问题：共享扫描要保留组内任一成员选中的 key，需要成员分数的 max，而不是均值。

### 方法关键点
- 学习 Surrogate Indexer：联合训练 head-wise query aggregation 与 scoring projections，每组 g 个 query 只扫描一次，得到 shared top-c；native indexer 在 c 候选内重排每个 query 的 top-k，主模型和稀疏 MLA 不动。
- 训练：以 native indexer 自身 top-k 并集 U 为正标签，点对 BCE 监督；随机池内在线挖掘 hard negatives；离线用缓存 activation，不加载 backbone，参数量约 0.095%。
- 硬件感知层特化：逐层用覆盖率下限 τ=96% 约束，按目标 GPU 实测 kernel latency 选择每层 (g,c)，将层间容忍差异直接转成加速。

### 关键结果
- DeepSeek-V4-Flash 上，LongBench-v2/LongMemEval/RULER 从 64K 到 1M token 对齐 dense indexer；RULER 1M 差 0.4 点。
- 1M token 索引加速最高 15.7×，端到端 prefill 最高 1.92×；层特化使同样覆盖下限下索引加速从 7.31× 提到 10.66×。
- 在 g=16 时 RULER 512K 为 91.36、索引加速 11.23×；对比 PIVOT-Refine g=8 为 87.88、加速 7.18×。

**最值得记住的一句话**：共享一次索引扫描的瓶颈不是候选 budget 不够，而是用 mean pooling 做代理查询会稀释个体需求；把代理查询本身学出来，并用每层硬件延迟决定分组宽度，能在不掉长上下文精度的前提下拿回接近理想 prefill 加速。

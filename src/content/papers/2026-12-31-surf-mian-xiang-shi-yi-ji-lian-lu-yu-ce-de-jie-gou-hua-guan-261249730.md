---
title: 'SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with
  Graph Foundation Models'
title_zh: SURF：面向十亿级链路预测的结构化关系融合检索
authors:
- João Pedro Rodrigues Mattos
- Donald Loveland
- Shubham Vij
- Kyle Montemayor
- Matthew Kolodner
- Arlei Silva
- Neil Shah
- Yozen Liu
affiliations:
- Rice University
- Snap Inc.
arxiv_id: '2612.49730'
url: https://arxiv.org/abs/2612.49730
pdf_url: https://arxiv.org/pdf/2612.49730
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 图基础模型 · 链路预测检索
tags:
- Graph Foundation Models
- Link Prediction
- Retrieval
- Structural Signatures
- MIPS
- Heterogeneous Graphs
one_liner: 在检索兼容图基础模型上引入预计算全邻域签名与轻量关系算子，实现表达性链路预测且保留MIPS索引
practical_value: '- 召回阶段若已有预训练节点嵌入，可离线构造全邻域结构签名（如 log-count Bloom sketch）并拼入候选向量；query
  侧用关系特定小矩阵融合结构证据，无需在线子图遍历，适合低延迟 MIPS/ANN 索引。

  - 采用「query-side task-local adaptation + frozen candidate cache」的分解：不同业务关系（点击、收藏、购买）共享同一候选索引，每关系只训练
  2×2 矩阵 + 3 个融合权重，避免负迁移且部署成本极低。

  - 结构签名必须用全量邻域，不能复用 backbone 采样子图；实验显示 fanout 15 时结构分数与全图分数平均负相关，fanout 100 相关性仅
  0.55–0.64，工程上应单独离线计算全图结构摘要。

  - 多分支分数融合前先做 RMS 校准很重要，去掉校准 MRR 下降 1.97–2.54pp；learned softmax 权重比等权融合更稳。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

动机：推荐/广告的召回可建模为异构图上的链路预测，图基础模型（GFM）能跨关系共享表示，但检索兼容的节点嵌入模型（如 GraphBFF/HGT）通常丢弃了共同邻居、路径等结构证据；而 NBFNet/ULTRA 等表达性链路预测模型需要 query-conditioned 在线图传播，无法使用固定候选向量的索引检索。SURF 的目标是在不牺牲 MIPS 索引的前提下引入关系条件结构推理。

方法关键点：
- 冻结预训练 backbone，离线缓存节点嵌入。
- 预计算全邻域结构签名：log-count Bloom signatures，H=2（一跳/二跳），raw 和 L2 归一化两个分支。
- 每个 domain-relationship 任务拟合轻量 query-side 线性通道混合算子 K_d,r（2×2），只变换 query 签名，候选签名不变；与 backbone 内积得分做 RMS 校准后的 learned softmax late fusion，每任务仅 11 个可训练标量。
- 将任务相关变换编译进 query 向量，候选向量固定，得分恢复为 inner product，支持 MIPS/HNSW 在线检索。
- 理论证明合适的签名通道可恢复 CN/RA/AA 和有限随机游走启发式。

关键结果：
- 16 数据集：HGT 骨干上 14/16 提升 MRR；Goodreads 0.47%→31.80%，Fitness 2.66%→24.44%，held-out Amazon-Text 1.06%→39.02%。
- GraphBFF 消融：采样检索 macro MRR 从 0.91%→13.57%；balanced negatives 从 61.93%→92.81%。
- 生产数据 3 任务、每骨干 10 亿+ 对：GraphBFF/HGT/GraphGPS MRR 相对提升 73.4%/183.6%/103.5%，Hits@1 提升 246–399%。
- 检索延迟：100k 候选 exact MIPS 68.5ms vs ULTRA 估计 633.8s，快约 9250 倍。

最值得记住的一句话：结构表达性和十亿级索引检索不必对立——把关系依赖计算限制在 query 侧，candidate 表示固定，就能用 inner product 保留可复用候选索引。

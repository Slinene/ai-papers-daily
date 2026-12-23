---
title: 'Supernova: Scaling Vector Search Evaluation to 10 Billion Vectors'
title_zh: Supernova：将向量搜索评估扩展到百亿向量
authors:
- Seth Ockerman
- Nathan LeRoy
- Athos Georgiou
- Marco Vasquez
- Seth Wolfgang
- Kyle Chard
- Matthieu Dorier
- Ian Foster
- Amal Gueroudji
- Robert Latham
affiliations:
- University of Wisconsin–Madison
- Qdrant Labs
- Argonne National Laboratory
- University of Chicago
- ETH Zurich
arxiv_id: '2612.37646'
url: https://arxiv.org/abs/2612.37646
pdf_url: https://arxiv.org/pdf/2612.37646
published: '2026-12-22'
collected: '2026-12-23'
category: Eval
direction: 向量检索评估与大规模基准生成
tags:
- vector database
- benchmark
- nearest neighbor search
- sparse vectors
- multi-vector search
- distributed computing
one_liner: 开源分布式工具与百亿向量基准，支撑稠密、稀疏、多向量及过滤检索评测
practical_value: '- 业务侧构建检索评测集时，除了 dense recall，应纳入 filtered、sparse、multi-vector 和
  metadata 条件，避免离线指标与线上效果脱节

  - 超大规模 embedding 生成可参考 Supernova 的分布式架构，将模型前向与索引构建解耦，支持多种 embedding 框架

  - 精确 ground truth 计算不必依赖单机大内存；用 20 台 EC2 实例 + 41.6 分钟 + $32.41 即可为 12 万查询算出精确召回基准，适合定期回归评测

  - 若自建向量库，dense search 性能可参考其对比结果：Supernova 比 FAISS/cuVS 快 2.17x/3.65x，对延迟敏感的电商搜索/推荐场景有直接参考价值'
score: 7
source: arxiv-cs.IR
depth: abstract
---

## 动机
现有向量数据库基准落后于真实检索负载：缺乏 filtered、sparse、multi-vector 检索，缺少 payload/metadata 和可供 recall 计算的精确 ground truth。构建百亿级基准面临 embedding 生成分布式扩展、以及 NN-search 超出单节点存储的挑战。

## 方法关键点
- 提出开源工具 Supernova，支持分布式 embedding 生成与可扩展 NN-search。
- 发布三个基准，其中 Q-FineWeb-10B 含 10B dense 向量 + 10B sparse 向量，附带 FineWeb 文本和 metadata，规模超 50 TiB。
- 支持 dense、sparse、multi-vector、filtered 四类检索评测，覆盖真实 VDB 使用模式。
- 利用 20 台 EC2 实例分布式计算精确 ground truth，避免单节点内存限制。

## 关键结果
- 在 dense、sparse、multi-vector、filtered 搜索上，Supernova 达到或超过现有 baseline；dense 搜索性能比 FAISS 快最高 2.17×，比 cuVS 快最高 3.65×。
- 为 120,000 条 dense/sparse/filtered 查询计算精确 ground truth，仅用 41.6 分钟、花费 $32.41。
- 表明大规模、多样化向量检索基准可低成本构建，并提供高性能 exact search 基线。

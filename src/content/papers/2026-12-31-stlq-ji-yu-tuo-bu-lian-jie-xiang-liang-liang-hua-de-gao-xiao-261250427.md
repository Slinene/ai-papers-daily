---
title: 'STLQ++: Efficient Index Construction and Search with Topological Linkage Vector
  Quantization'
title_zh: STLQ++：基于拓扑链接向量量化的高效索引构建与搜索
authors:
- Kuizhi Liu
- Xindi Ma
- Xiangyu Wang
- Keyong Hong
- Junying Zhang
- Qi Jiang
- Chen Gong
- Jianfeng Ma
affiliations:
- School of Cyber Engineering, Xidian University
arxiv_id: '2612.50427'
url: https://arxiv.org/abs/2612.50427
pdf_url: https://arxiv.org/pdf/2612.50427
published: '2026-12-31'
collected: '2027-01-01'
category: Other
direction: 向量量化 · ANN 索引加速
tags:
- Vector Quantization
- ANN Search
- Multi-Codebook Quantization
- SIMD
- Index Construction
one_liner: 改进时空拓扑链接量化，降低构建成本并加速检索，同时提升低比特 ANN 精度
practical_value: '- **低比特量化中利用向量间拓扑冗余**：STLQ++ 通过有向森林编码跨向量依赖，可在同等码率下降低重建误差。在电商 Embedding
  召回或 RAG 知识库构建时，可以借鉴其思想，对高密度向量簇做链式编码，节省存储同时保持精度。

  - **快速索引构建：ranked single-deviation encoder + 交替全量重放**：减少码本初始化开销，用交替训练摊销有向森林的重复构建成本。对于需要频繁重建索引的业务（如每日更新的商品向量库），可显著降低离线工程耗时。

  - **SIMD 加速扫描与依赖解耦**：将并行码字打分与串行父分数累积分离，优化内存布局，适合用 AVX/NEON 指令加速大规模向量检索。推荐服务中可对量化索引这样改造，提升
  QPS 并降低延迟。

  - **零额外存储的 ADC 校准**：复用现有 norm labels 补偿范数失真，不增加每向量存储。在部署量化模型时，这种轻量校准技巧可无损提升距离计算精度，尤其适合存储受限的端侧或边缘检索场景。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：多码本量化（MCQ）广泛用于近似最近邻搜索，但传统方法独立编码每个向量，忽略邻近向量之间的空间冗余，低比特预算下精度受限。此前的 STLQ 通过紧凑有向森林利用跨向量冗余，但构建成本高、检索存在串行遍历依赖。

**方法关键点**：
- 索引构建：提出 ranked single-deviation encoder 改善码本初始化，减少昂贵细化步骤；交替全量重放训练管线摊销有向森林的重复构建开销。
- 检索：设计 SIMD 加速扫描方案，优化内存布局，通过将并行码字打分与串行父分数累积解耦，消除遍历依赖；轻量 ADC 校准复用已有 norm labels 补偿范数失真，不增加每向量存储。

**关键结果**：在百万级和十亿级数据集上，STLQ++ 相比现有方法通常取得更低重建误差和更优 recall-throughput 折中，同时构建成本相对 STLQ 大幅降低，检索吞吐提升。

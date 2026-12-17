---
title: 'Count Bytes, Not Vectors: At Equal Storage, Many Low-Bit Vectors Beat Few
  Full-Precision Ones'
title_zh: 数字节不数向量：同等存储下，多低比特向量优于少全精度向量
authors:
- Umut Halil
- Max Riffi-Aslett
affiliations:
- JPMorgan Chase
- Imperial College London
arxiv_id: '2612.23342'
url: https://arxiv.org/abs/2612.23342
pdf_url: https://arxiv.org/pdf/2612.23342
published: '2026-12-14'
collected: '2026-12-17'
category: RAG
direction: 检索索引压缩 · 低比特量化
tags:
- Late interaction
- Index compression
- Quantization
- Vector retrieval
- k-means
- ColPali
one_liner: 在相同存储预算下，k-means生成大量1-2比特质心比存储少量全精度向量检索效果更好
practical_value: '- 在电商多模态搜索或向量召回中，若使用多向量表示（如商品图片 patch 向量、文本 token 向量），可直接用 k-means
  聚类每个 item 的向量，并将质心以 1-2 bit 量化存储，大幅降低存储成本且保持检索质量。

  - 存储预算分配时，应优先增加向量数量（质心数量）并降低每维度 bit，而非追求单向量高精度；这一发现可指导工程资源分配，避免过度量化单个向量但保留过少向量。

  - 工程实现简单：仅需 k-means + 标量量化，无需训练复杂压缩模型，可在现有检索系统（如 RAG pipeline 的索引端）快速落地。

  - 对于内存受限或需要实时检索的场景，该方法可显著降低索引占用，适合边缘部署或大规模商品库的压缩。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

## 动机
晚期交互检索器（如 ColPali）每页存储约一千个 128 维向量，bf16 下占用 258KB，索引存储成本高。压缩方法可减少向量数、维度或每维度 bit 数，但现有工作多在单一维度上比较，缺乏公平的存储预算对比。

## 方法关键点
论文在同一字节预算（256B 到 16KB）下对比多种压缩器。核心思路：用 k-means 将每页的向量聚成若干质心，然后以不同 bit 数量化质心（1-2 bit vs bf16）。在相同字节数下，比较“更多低比特质心”与“更少全精度质心”的效果。

## 关键结果
在 ViDoRe v1 上，1KB 预算下存储 64 个 1-bit 质心比存储 4 个 bf16 质心 nDCG@5 提升 12.6 个百分点。该优势在最高 4KB 预算内持续，且在第二个检索器及 ViDoRe v2/v3 上复现。没有任何测试的压缩器（剪枝、合并、量化）能显著超越 1-bit 质心的 k-means。

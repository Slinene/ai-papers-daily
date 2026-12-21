---
title: 'Beyond Weight Reconstruction: Layer-Wise Compression Sensitivity in Large
  Language Models'
title_zh: 超越权重重构：大语言模型分层压缩敏感性
authors:
- Jorge Martínez Martín
- Jordi Duch
- Alejandro Mata Ali
- Miguel Franco Hernando
- Sergio Muñiz Subiñas
- Javier Sedano
- Kevin Monsálvez Pozo
affiliations:
- Instituto Tecnológico de Castilla y León, Burgos, Spain
- Universitat Rovira i Virgili, Tarragona, Spain
- Universitat de València, Valencia, Spain
arxiv_id: '2612.30995'
url: https://arxiv.org/abs/2612.30995
pdf_url: https://arxiv.org/pdf/2612.30995
published: '2026-12-18'
collected: '2026-12-21'
category: LLM
direction: LLM 压缩 · 敏感度感知
tags:
- LLM Compression
- Activation-Aware
- Tensor Network
- Sensitivity Analysis
- MPO
- Post-Training
one_liner: 提出激活感知矩阵乘积算子AMPO，缓解LLM后训练压缩中特定层灾难性崩溃并降低困惑度
practical_value: '- 在压缩/量化线上 LLM 时，先对少量业务数据做激活分布统计，用 activation-aware 或 Fisher 权重修正压缩误差，避免只看权重
  L2 导致线上效果突崩。

  - 分层敏感度差异极大：建议按层配置压缩率/秩，对早期 attention 和极端脆弱 MLP 层降低压缩力度或跳过，而不是全局统一。

  - AMPO 的输入通道缩放+推理端补偿无需额外训练，可应用到 SVD/张量网络等低秩压缩方案中，部署成本低。

  - 压缩后用 calibration 数据的困惑度/下游指标而非仅参数减少量评估，尤其关注少数敏感层功能崩溃，防止线上事故。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：标准低秩/张量网络压缩只最小化权重重构误差，忽略输入激活分布的各向异性，可能导致功能退化非均匀甚至灾难性崩溃。

**方法关键点**：对 Qwen3-1.7B/8B 做逐层敏感度扫描，发现譬如 Qwen3-1.7B 的 layer-2 MLP 在低压缩比下即功能崩溃，传统权重误差无法暴露，但激活/Fisher 加权误差可以。提出 AMPO：利用经验激活统计对输入通道重缩放，再进行 sequential TT-SVD 截断，推理端补偿缩放且无需微调；FWMPO 扩展采用 Fisher-like 梯度统计。与 SVD/ASVD 做 rank-matched 对照，覆盖单层扫描和 10%/20% 全局参数缩减的多层压缩。

**关键结果**：AMPO 能防止敏感层灾难性崩溃，在 WikiText-2 和 Penn Treebank 上困惑度一致优于 weight-only MPO；但整体收益仍较有限，早期 attention 层依旧脆弱，说明需结合功能预条件与敏感度感知的秩分配。

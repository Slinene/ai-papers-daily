---
title: 'Attention Regulates Resolution, Not Sharpness: A Diffraction Limit for the
  Softmax Scale'
title_zh: 注意力调节分辨率而非锐度：Softmax 尺度的衍射极限
authors:
- Meiying Xue
- Yu Wang
- Bing Zhou
affiliations:
- Shenzhen Institutes of Advanced Technology, Chinese Academy of Sciences
- Cellopus AI
arxiv_id: '2612.29209'
url: https://arxiv.org/abs/2612.29209
pdf_url: https://arxiv.org/pdf/2612.29209
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: Transformer 注意力尺度与归一化机制
tags:
- attention
- softmax scale
- normalization
- resolution
- architecture search
one_liner: 最优注意力softmax尺度不随头维度增长，稳定在s≈16，并提出分辨率度量作为诊断
practical_value: '- 在电商/搜索推荐模型的 Transformer 层中，若 Q/K 经 gain-free 归一化（如 RMSNorm/LayerNorm
  无 γ），可尝试固定 softmax scale=16，而非默认 √D，尤其当 head_dim=64 或 128 时，论文显示可减少约 1%/0.2% 的 loss
  penalty。

  - 做架构对比（如不同 head 数、不同 head_dim）时，不要直接用 √D 缩放，否则会把 scale artifact 混入容量比较；统一 scale=16
  后再评估。

  - 用 resolution = top-key logit margin / ln N 作为诊断指标：模型训练后若 resolution 落在 1.0–1.1
  附近，说明注意力尺度接近最优；偏离过远可考虑调整 scale 或检查归一化。

  - 避免使用可学习 per-channel gains（如 QKV 的 γ 参数），它们会吸收 scale 效应，掩盖尺度配置问题；推荐 gain-free 归一化以保持
  scale 可解释、可调。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**

标准 scaled dot-product attention 用 √D 缩放 logits，只为保持初始化方差。但该选择是否真正最优？作者将 gain-free 归一化后的 Q/K 代入，logits 可分解为余弦相似度与显式 scale s 的乘积，从而可独立扫描 s。

**方法与关键发现**

固定其余超参，对数网格扫描 s。发现 loss 最优 scale 不随 head dimension 变化：在 64 维和 128 维 head 上均为 s=16（2K 上下文），覆盖 25M–393M 参数、512–8K 上下文、6K–32K 词表，文本与 RNA 均成立；到 32K tokens 时最优值才变锐一步。

**结果**

√D 缩放带来可量化的 loss penalty：D=128 时约 0.2%，D=64 时约 1%，且不随模型增大而消失，32K 上下文时增大 4–5 倍。在 √D 下，宽网络大 head 比深网络小 head 的差距被放大 2.2 倍，说明架构比较中混入了 scale artifact。可学习 scale 不优于固定 s=16；可学习 per-channel gains 会完全吸收 scale，因此推荐 gain-free 归一化。

作者提出分辨率指标：top-key logit margin / ln N，称为 diffraction limit。在 24 个文本最优配置中，分辨率稳定在 1.00–1.08，表明最优尺度更接近固定分辨率而非固定锐度。

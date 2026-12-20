---
title: 'Already Compressed: A Study of Projection Heads and Index Compression in Visual
  Late-Interaction Retrieval'
title_zh: 视觉后期交互检索中投影头与索引压缩的研究
authors:
- Michal Průšek
- Matyáš Veselý
- Jiří Franc
affiliations:
- Faculty of Nuclear Sciences and Physical Engineering, Czech Technical University
  in Prague
- Institute of Information Theory and Automation, Czech Academy of Sciences
arxiv_id: '2612.28349'
url: https://arxiv.org/abs/2612.28349
pdf_url: https://arxiv.org/pdf/2612.28349
published: '2026-12-17'
collected: '2026-12-20'
category: Multimodal
direction: 多向量视觉检索索引压缩
tags:
- late interaction
- multi-vector retrieval
- index compression
- binarization
- visual document retrieval
- projection head
one_liner: 投影头让视觉 late-interaction 索引提前压缩，去掉投影头再二值化可几乎无损大幅减容
practical_value: '- 视觉产品或文档的 late-interaction 检索如果要做激进压缩，优先选 head-less checkpoint；带
  projection head 的 checkpoint 在索引构建前已把向量压短，后处理量化空间很小。

  - 对 head-less 多向量索引，可以先 PCA 降到 1024 维再做 1-bit 二值化，索引体积可缩 32 倍而 nDCG@10 基本不变；电商商品图、广告素材检索可直接复用这一管线降存储成本。

  - 压缩不能只看 checkpoint 类型或离线指标，应在目标语料上做非劣效检验，设置如 0.01 nDCG@10 的 margin，并对多次测试做校正，避免误判压缩无损。

  - 如果现有业务依赖某个带 projection head 的视觉检索模型，可尝试在索引端绕过该 head，直接用 backbone 隐状态再压缩，可能同时获得更小、更好的索引。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：视觉 late-interaction 检索器为每个图像 patch 存一个向量，索引极大；不同开源 checkpoint 对后处理压缩的容忍差异明显，但原因不清。

方法：在 11 个 checkpoint、3 个语料上测试 int8 索引二值化到 1 bit/dim，即体积降至 int8 的 1/8，并做非劣效检验，margin 为 0.01 nDCG@10，344 次多重校正。关键干预包括把 head-less checkpoint 降到 128 维，绕过 projected checkpoint 的 projection head，以及 PCA 到 1024 维后再二值化。

关键结果：head-less checkpoint 二值化后 nDCG@10 损失最多 0.0043，projected 为 0.007–0.048；ViDoRe 上所有 head-less 都通过 8 倍压缩认证，而 projected 最大只认证 2.7–6.3 倍；绕过 projection head 后两个 projected checkpoint 得到比原生更小且更好的索引；ColEmbed 上 PCA 再二值化可无损缩容 32 倍。

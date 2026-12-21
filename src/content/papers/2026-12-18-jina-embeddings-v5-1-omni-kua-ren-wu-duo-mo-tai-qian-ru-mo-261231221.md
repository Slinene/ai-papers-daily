---
title: 'jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities'
title_zh: jina-embeddings-v5.1-omni：跨任务多模态嵌入模型改进
authors:
- Florian Hönicke
- Saba Sturua
- Quentin Herreros
- Michael Günther
- Andreas Koukounas
- Georgios Mastrapas
- Mohammad Kalim Akram
- Maximilian Werk
- Han Xiao
affiliations:
- Jina by Elastic
arxiv_id: '2612.31221'
url: https://arxiv.org/abs/2612.31221
pdf_url: https://arxiv.org/pdf/2612.31221
published: '2026-12-18'
collected: '2026-12-21'
category: Multimodal
direction: 多模态 embedding 续训与任务适配
tags:
- multimodal embeddings
- omni-modal retrieval
- continued training
- LoRA
- catastrophic forgetting
- Matryoshka truncation
one_liner: 续训提升多模态 embedding 模型，视频检索大幅提升且保持文本与文档检索性能
practical_value: '- 多模态 embedding 续训方法可直接用于电商商品检索：使用 LoRA 适配器对预训练视觉/音频编码器做轻量微调，同时冻结
  backbone，避免重训整个模型，降低训练成本。

  - 标签锚定对比损失（label-anchored contrastive loss）能提升分类类 embedding 质量，适合商品类目预测、内容打标等任务，可以迁移到广告素材分类。

  - Matryoshka truncation 与低比特量化支持同一 embedding 按需截断维度并压缩存储，适合大规模商品库/内容库的 embedding
  索引，在召回阶段平衡精度与内存。

  - 文档选择性自蒸馏保持视觉文档检索能力，对需要同时处理商品主图、详情页图文的多模态检索系统有借鉴意义。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

多模态 embedding 训练数据在图像、音频、视频上远少于文本，导致模型跨模态能力不均衡。jina-embeddings-v5-omni 曾通过冻结文本教师、仅训练轻量 projector 来对齐模态，但视频和分类任务仍有明显短板。

本工作在 v5-omni 基础上做 staged continued training：不仅训练投影层，还在视觉和音频编码器中引入 LoRA 适配器并更新文本任务 LoRA；使用文档选择性自蒸馏保留视觉文档检索，用监督对比和标签锚定对比损失提升分类；同时大幅扩增多模态训练数据规模与多样性。

在五个基准（MTEB Multilingual v2、MIEB、MAEB、MVEB、MMEB-V3）上，两个新模型 nano（0.95B）和 small（1.56B）的均值分别比 v5-omni 提高 5.3 和 3.3 点，其中视频检索提升最明显（+12.0 / +8.4），多语言文本与视觉文档检索性能基本持平。合并任务适配器后模型架构与 v5-omni 完全相同，且 embedding 支持 Matryoshka 截断和低比特量化。

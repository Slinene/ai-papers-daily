---
title: 'Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier
  of VAEs for Multimodal Synthesis'
title_zh: 噪声潜在语义对齐突破 VAE 重建-扩散边界
authors:
- Shilong Zhang
- Shoufa Chen
- Yatai Ji
- Hui Ding
- Wei Peng
- Fanny Yang
- Lu Guo
- Mindi Yuan
- Wei Liu
- Ping Luo
affiliations:
- The University of Hong Kong
- Meta AI
- Meta Superintelligence Labs
arxiv_id: '2612.27231'
url: https://arxiv.org/abs/2612.27231
pdf_url: https://arxiv.org/pdf/2612.27231
published: '2026-12-16'
collected: '2026-12-28'
category: Multimodal
direction: 多模态 VAE · 噪声潜在语义对齐
tags:
- VAE
- Latent Diffusion
- Noisy Latent Alignment
- Multimodal
- Semantic Denoiser
- Representation Learning
one_liner: NoLA 对齐噪声潜在与预训练语义表征，显著提升图像/视频/语音 VAE 的重建-扩散上界
practical_value: '- 若在电商广告/商品视频生成中采用 latent diffusion，可替换或微调 VAE 使用 NoLA 的对齐策略：不只在
  clean latent 上对齐语义，而通过 semantic denoiser 对齐 noisy latent，能提升生成器可建模性，减少后续扩散步数或提高生成质量。

  - 目标表征选择原则可直接复用：针对生成任务的语义维度（文本、动作、人脸、手部），选用对应理解任务的预训练编码器作为对齐目标；多目标组合可提升多模态可控生成，适合商品文案+图像/视频联合生成场景。

  - 工程实现上关注四个坑：信息黑客、高噪偏置、clean-target 混淆和通道不平衡；在自建 VAE 训练时可通过 stop-grad、噪声条件平衡、通道归一化等缓解，避免语义对齐失效。

  - 对推荐排序/召回本身直接收益有限，但若团队自研多模态生成式推荐（如生成商品图/短视频）或需要高效 latent 表示，可借鉴其提升 latent 语义质量，降低下游
  diffuser 训练成本。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

**动机**：VAE 作为潜在扩散模型核心组件，长期存在重建质量与扩散可建模性的权衡；现有方法只对齐干净潜在表示，但生成器实际读入的是带噪潜在 zt，部分图像/视频信息已丢失，对齐 clean latent 不足。

**方法关键点**：提出 NoLA，核心是 noisy semantic learning——用 semantic denoiser 将不同噪声水平下的潜在变量对齐到预训练表征；识别并克服信息黑客、高噪偏置、clean-target 混淆和通道不平衡四类障碍；确立表征目标选择原则：某一理解任务强（如文本、动作、人脸、手部）的表征可提升对应扩散能力，并可组合多个目标。

**关键结果**：在图像和视频上相对社区开源 VAE 显著抬高重建-扩散上界，且方法自然扩展到语音等多模态，说明噪声潜在语义对齐通用有效。

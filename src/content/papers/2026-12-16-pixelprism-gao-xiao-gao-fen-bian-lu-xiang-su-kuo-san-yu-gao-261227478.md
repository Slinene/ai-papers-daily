---
title: 'PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview'
title_zh: PixelPrism：高效高分辨率像素扩散与高保真预览
authors:
- Lehan Yang
- Haitian Zheng
- Zhifei Zhang
- Daniel Lin
- Yiwei Hu
- Xin Lin
- Zhe Lin
- Sheng Li
affiliations:
- University of Virginia
- Adobe Research
- Independent Researcher
- UC San Diego
arxiv_id: '2612.27478'
url: https://arxiv.org/abs/2612.27478
pdf_url: https://arxiv.org/pdf/2612.27478
published: '2026-12-16'
collected: '2026-12-20'
category: Multimodal
direction: 高效高分辨率扩散生成 · 预览一致
tags:
- diffusion
- high-resolution
- text-to-image
- efficiency
- preview
- multimodal
one_liner: 冻结低分辨率扩散出预览，轻量分支添加高分辨率细节，同一采样循环内两分支一致去噪
practical_value: '- 预览一致性框架可迁移到广告物料/商品图生成的快速迭代：先用低分辨率扩散快速出多个候选（预览），选定后仅对选定候选进行高分辨率细节增强，避免昂贵的直接高分辨率采样。

  - 冻结主干 + 轻量分支架构：在业务中已有低频训练好的生成模型，新增高分辨率分支（类似 LoRA 或 adapter）即可扩展，无需重新训练主干，降低算力门槛。

  - closed-form timestep matching 将两分支统一在同一采样循环，保证输出与预览高 PSNR 一致；可借鉴到多尺度生成、超分辨率或图像编辑，保证不同分辨率阶段内容不漂移。

  - 对需要批量生成高分辨率素材的场景（如商品主图、活动 Banner），通过控制 coarse 分辨率进行预览筛选，只对 chosen 图像跑 prism 分支，整体吞吐可大幅提升（论文中
  2.1x/7.3x 加速）。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：像素扩散模型在文本到图像生成中像素级保真度高，但高分辨率生成效率低。实际用户常尝试多个 prompt/seed 只保留最满意图像，因此效率和预览体验很重要。现有方案要么用更大 patch 损失细节，要么在独立阶段超分导致内容改变或细节不足。

**方法关键点**：利用像素空间允许跨分辨率解耦的特性，提出 PixelPrism 双分支统一去噪框架。coarse 分支为冻结的预训练像素扩散模型，在低分辨率去噪生成语义结构并输出预览；轻量 prism 分支在高分辨率添加细节；通过 closed-form timestep matching 使两分支在同一采样循环中对同一图像同时去噪，无需独立超分阶段。

**关键结果**：以 DeCo 和 PRX-Pixel 作为 coarse 分支，PixelPrism 在 1K 分辨率比 DeCo 快 2.1 倍，在 4K 分辨率比 PRX-Pixel 快 7.3 倍；输出与预览一致，4K 输出平均到 2K 后与预览中位 PSNR 达 50.7 dB。

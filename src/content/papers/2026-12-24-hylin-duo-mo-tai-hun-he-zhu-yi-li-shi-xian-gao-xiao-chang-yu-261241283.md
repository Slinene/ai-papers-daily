---
title: 'HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language
  Models'
title_zh: HyLin：多模态混合注意力实现高效长上下文视觉语言模型
authors:
- Xuerui Qiu
- FangZhi Zhong
- Shaowei Gu
- Jianing Liu
- JiaKui Hu
- Jiabo Tong
- Anjie Hu
- Yitong Duan
- Bo XU
- Guoqi Li
affiliations:
- Institute of Automation, Chinese Academy of Sciences
- School of Future Technology, University of Chinese Academy of Sciences
- Zhongguancun Academy
- Peking University
- Beihang University
arxiv_id: '2612.41283'
url: https://arxiv.org/abs/2612.41283
pdf_url: https://arxiv.org/pdf/2612.41283
published: '2026-12-24'
collected: '2026-12-25'
category: Multimodal
direction: 多模态 VLM 混合注意力加速
tags:
- hybrid attention
- linear attention
- VLM
- video generation
- layer selection
- knowledge distillation
one_liner: 提出模态感知混合注意力 HLWA，视觉走线性压缩、文本走全前缀 softmax，误差引导选择性保留全注意力
practical_value: '- 多模态商品理解：在处理商品图片/视频描述时，可对视觉 token 使用线性注意力（如 Gated DeltaNet）压缩全局信息，而对文本
  token 保留 causal softmax，节省大量预填充和 KV cache。

  - 层选择策略：通过“校准误差 + 下游敏感度”联合排名选择少数层保留 full attention（本文 25%），可推广到推荐系统多模态 Transformer
  的加速，避免均匀混合导致性能损失。

  - 蒸馏与微调流程：四阶段（calibration → layer selection → KD → SFT）能稳定地将 full attention teacher
  迁移到混合架构，适合业务中从大模型蒸馏轻量版。

  - 视频生成加速：对于广告视频生成等重计算场景，可借鉴双向 ReLU 线性注意力与局部 SWA 的结合，在几乎不损失生成质量的前提下获得 1.94× 加速。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

## 动机
视觉语言模型和视频扩散模型在长序列（高分辨率图像、视频）下，softmax attention 的二次复杂度成为严重瓶颈。现有混合方案要么在层间均匀混合、要么忽略模态差异，导致性能损失。作者观察到视觉 token 的注意力分布较为弥散、可压缩，而文本 token 需要精确的 token 级检索，且不同层对替换的敏感度差异极大。

## 方法关键点
- **HLWA 算子**：在可替换层中，对视觉 query 使用 Gated DeltaNet（线性注意力）压缩全局视觉上下文，对文本 query 使用因果 softmax attention 覆盖完整文本前缀，输出后按原始多模态顺序重排。
- **层选择**：结合理论校准误差（operator error）和下游任务敏感度（validation drop），对每层打分，保留 top-25% 为 full attention，其余替换为 HLWA。
- **多模态位置编码**：采用 Multimodal RoPE，对图像/视频的时空坐标分别编码，保持相对位置关系。
- **训练流程**：四阶段：①逐层校准线性注意力参数；②联合选择 FA 层；③知识蒸馏（KL 散度）；④生成式 SFT。
- **视频 DiT 扩展**：将“全局压缩 + 精确检索”原则应用到双向 DiT，使用双向 ReLU 线性注意力 + 局部 SWA 并行。

## 关键实验
- 基于 Qwen2.5-VL-3B/7B 初始化，保留 25% FA 层。
- 图像理解 11 个 benchmark：3B 模型在 MMBench 上 79.8（超过原 teacher 77.4），OCRBench 807 vs 797；7B 在 MMB 上 83.4 接近 teacher 82.6。
- 视频理解：3B 在 VideoMME 60.6（teacher 61.5），7B 在 VideoMME 63.9（teacher 65.1）。
- 效率：64K tokens 下，HLWA 算子前向加速 31.2×，端到端 prefill 2.1×、decode 3.6×，峰值内存降低 3.4×。
- 视频生成：HunyuanVideo-13B 加速 1.94×，VBench Final 82.86（超过 FA3 baseline）。

**最值得记住的一句话**：高效注意力应该根据模态和层深度动态分配计算——视觉 token 用线性状态压缩，文本 token 保留全前缀检索，并用误差与敏感度联合决定哪些层必须保留全注意力。

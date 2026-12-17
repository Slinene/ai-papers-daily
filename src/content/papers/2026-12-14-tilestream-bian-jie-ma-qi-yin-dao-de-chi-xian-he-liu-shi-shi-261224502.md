---
title: 'TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding'
title_zh: TileStream：编解码器引导的离线和流式视频理解全能模型
authors:
- Kaichen Zhang
- Wei Liu
- Wei Huang
- Peixian Chen
- Weibo Gu
- Xing Sun
- Xiaojuan Qi
affiliations:
- HKU
- Tencent Youtu Lab
arxiv_id: '2612.24502'
url: https://arxiv.org/abs/2612.24502
pdf_url: https://arxiv.org/pdf/2612.24502
published: '2026-12-14'
collected: '2026-12-17'
category: Multimodal
direction: 视频理解 · codec 引导 token 压缩
tags:
- codec-guided
- streaming video
- VLM
- token compression
- audio-visual
- efficient inference
one_liner: 用编解码 bitcost 引导空间自适应合并，统一离线 QA 与流式音视频交互，视觉 token 减少 2.5-3.5 倍，TTFT 从 10.5s
  降到 3.51s。
practical_value: '- 推荐/广告场景处理商品视频、直播切片时，可借鉴 bitcost 引导的空间合并策略：用视频编解码器的编码代价作为重要性先验，对预测性强的背景/静态区域下采样成大
  tile，对高信息区域保留细粒度，在不丢空间覆盖的前提下压缩多模态编码 token。

  - 统一模型同时支持离线批处理和流式增量推理，由语言模型自主决定响应时机和输出速率，适合直播带货实时解说、视频客服等 Agent 场景，避免固定帧率轮询带来的延迟和冗余。

  - 只复用预训练视觉编码器并做单阶段 post-training，不引入 motion/residual 专用编码器和多阶段对齐；迁移到业务多模态模型时，优先通过输入侧
  token 合并/选择适配长视频，降低工程复杂度。

  - 因果 1 秒窗口交织音视频与文本的流式组织方式，可作为实时多模态 Agent 的架构参考，尤其在需要低首字延迟的交互式视频理解中。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：离线视频 QA 和流式交互需要大时间范围覆盖，但密集帧 token 化使长视频处理成本过高。现有 codec 方法用 patch selection 会丢失空间区域，或引入 motion/residual 专用编码器和额外对齐阶段。

**方法关键点**：TileStream 是 codec-based omni VLM，将视觉 tile、对齐音频和文本交织在因果 1 秒窗口中，单个模型同时处理离线 QA 和增量流式，由语言模型自主决定响应时机和输出速率。其核心 tokenizer 用 codec bitcost 引导空间粒度：预测性强的相邻区域合并为粗 tile，高编码代价区域保留细粒度，从而保留每个采样帧的完整空间覆盖并复用预训练 RGB 视觉编码器。仅需单阶段 post-training（约 10.2B tokens）将 Qwen3.5-9B 适配到两种设定。

**关键结果**：相比 dense input，视觉 token 减少 2.5–3.5 倍；256 帧前缀的 TTFT 从 10.50s 降至 3.51s。在 OVO-Bench 上 63.08，StreamingBench 上 57.51，超过 codec-based 模型 9 分以上；与基座模型在 OVO-Bench 基本持平（+0.46），StreamingBench 提升 9.28 分，Video-MME-v2 精度提升 4.28 分。

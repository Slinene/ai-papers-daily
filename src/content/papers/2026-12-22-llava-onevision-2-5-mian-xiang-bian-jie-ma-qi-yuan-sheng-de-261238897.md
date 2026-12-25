---
title: 'LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence'
title_zh: LLaVA-OneVision-2.5：面向编解码器原生的全帧率流式视觉理解
authors:
- Yin Xie
- Yunyao Yan
- Weisong Liu
- Feilong Tang
- Zijun Li
- Kaicheng Yang
- Yize Liu
- Weiyang Jin
- Xinjie Zhang
- Xiaoyi Zhang
affiliations:
- Glint Lab
- MVP Lab
arxiv_id: '2612.38897'
url: https://arxiv.org/abs/2612.38897
pdf_url: https://arxiv.org/pdf/2612.38897
published: '2026-12-22'
collected: '2026-12-25'
category: Multimodal
direction: 多模态流式视频理解 · Codec tokenization
tags:
- Streaming Video Understanding
- Codec Tokenization
- Multimodal LLM
- Fork-and-Commit
- Adaptive Peak-Canvas
- Computer-Use Agents
one_liner: 通过 codec 原生 tokenization 与 fork-and-commit 双工推理，实现 30fps 流式视频理解并大幅减少视觉
  token
practical_value: '- 直播电商、短视频实时审核或客服 Agent 看屏幕等场景，可复用 codec 原生 tokenization：直接从视频码流中获取
  coding cost 来选择活跃空间块，在固定视觉 token budget 下保持全空间覆盖，避免均匀抽帧导致的信息丢失，同时将视觉 token 数降低 2.3–24.1×，显著节省推理成本。

  - fork-and-commit 双工推理架构可迁移到需要持续感知流式输入并同时生成响应的 Agent 系统：父流持续处理新帧，fork 出的 decoder
  生成回复后再 commit 回父流记忆，将 2048 token 响应期间的峰值帧延迟从 25.2s 降到 187ms，适合边看直播边生成商品讲解、实时互动话术等场景。

  - 统一离线与流式视频理解共享权重，可让同一套 VLM 同时服务离线视频标注、召回和在线流式交互任务，减少多模型维护成本；APC 的 block 选择策略也可作为多模态推荐系统中视频特征提取的前置压缩模块。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：高帧率视觉感知对 computer-use agents 和 embodied AI 至关重要，但当前开源 VLM 多采用均匀抽帧，难以在固定 token budget 下同时保留快速局部运动和全局场景上下文，且推理时无法边看边答。

**方法关键点**：提出 LLaVA-OneVision-2.5（4B/9B），统一离线与流式视频理解，支持最高 30fps 的 codec 原生流式输入。核心包括：① Adaptive Peak-Canvas (APC)：利用视频码流中的 coding cost 在每个空间位置选取最活跃的 block，保证固定 visual token budget 下全空间覆盖；② fork-and-commit 双工推理：父流持续编码新帧，fork 出的 decoder 生成响应后再 commit 回父流 memory，实现生成期间不阻塞视觉感知。

**关键结果**：OV2.5-9B 在 23 个离线视频 benchmark 中 22 个超过 Qwen3.5-9B；在 10 个 benchmark 上以 2.3–24.1× 的 visual token 削减达到或超过 Qwen3.5-9B 最优分数。流式基准 OVO-Bench 上取得 72.0，超过 MOSS-VL-11B 的 70.2；RefSpatial-Bench 上超过 Qwen3.5-9B 21.4 分。输入 1 fps 时，fork-and-commit 将 2048 token 响应的峰值帧延迟从 25.2s 降至 187ms。

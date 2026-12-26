---
title: 'OmniRefill: Reclaiming Audio KV Budgets for Active Visual Refilling in Omni-Modal
  Videos'
title_zh: OmniRefill：回收音频 KV 预算进行主动视觉填充的 omni-modal 视频框架
authors:
- Zhiruo Zhou
- Zelin Li
- Xiwen Chen
- Kangkang Dong
- Xiaojun Zhu
- Houde Liu
affiliations:
- Tsinghua University
- Wuhan University of Technology
- Shanghai Jiao Tong University
arxiv_id: '2612.30684'
url: https://arxiv.org/abs/2612.30684
pdf_url: https://arxiv.org/pdf/2612.30684
published: '2026-12-18'
collected: '2026-12-26'
category: Multimodal
direction: 多模态大模型 KV cache 主动重分配
tags:
- Omni-modal LLM
- KV cache compression
- video understanding
- training-free
- audio-visual reasoning
- inference optimization
one_liner: 发现音频 token 挤占多模态 KV 缓存，提出训练免费的 OmniRefill 主动重分配，以更低 KV 超全量精度
practical_value: '- 多模态视频理解服务（如商品介绍视频、直播切片、广告素材分析）中，音频 token 常占大量 KV 预算，可借鉴其低重要性音频
  token 剪枝策略，把算力留给关键视觉帧，长视频场景下反而提升准确率。

  - 训练免费的 KV 重分配无需额外训练，能快速集成到现有推理 pipeline，适合业务侧低成本验证多模态 LLM 优化。

  - 逆熵融合全局与局部预测的机制可迁移到其他多路预测融合，例如商品标题与图片特征融合打分。

  - 对 30B MoE 模型提速 1.42-1.73x 的结果提示：在复杂多模态 Agent 链路中，KV 主动管理可成为降低延迟的有效手段。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

**动机**：统一 omni-modal 语言模型（MiniCPM-o、Qwen2.5-Omni、Qwen3-Omni）在共享 KV cache 中存储密集音频流和稀疏视频帧，现有训练免费压缩器只能被动剪枝，无法恢复漏掉的视觉细节。作者在三种模型代际上通过白盒探测和随机驱逐对照发现：音频 token 占音频-视觉槽位的 61.9%–77.8%，同比挤压视觉注意力。

**方法关键点**：提出 OmniRefill，训练免费框架，主动重分配 KV 预算。丢弃低重要性音频 token 原地释放槽位，按单调顺序填充密集局部帧，并用逆熵融合合并全局和局部预测。

**关键结果**：在三个基准上，OmniRefill 在 0.835× active KV 下超过全 KV 精确度；长视频仅用 0.449× KV 还能 +4.52 点；在全部 12 个匹配预算设置中胜过三个近期全模态压缩器；将 30B MoE cascade 加速 1.42×–1.73× 且精度相当。

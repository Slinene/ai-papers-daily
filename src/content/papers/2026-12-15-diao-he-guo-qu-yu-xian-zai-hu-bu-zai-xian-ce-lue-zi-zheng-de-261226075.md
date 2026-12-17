---
title: 'Harmonizing Past and Present: Streaming Video Understanding via Complementary
  On-Policy Self-Distillation'
title_zh: 调和过去与现在：互补在线策略自蒸馏的流式视频理解
authors:
- Junwei Chen
- Jinrui Zhang
- Zhiyuan Qi
- Lei Zhang
affiliations:
- The Hong Kong Polytechnic University
- OPPO Research Institute
arxiv_id: '2612.26075'
url: https://arxiv.org/abs/2612.26075
pdf_url: https://arxiv.org/pdf/2612.26075
published: '2026-12-15'
collected: '2026-12-17'
category: Multimodal
direction: 流式视频理解 · 在线自蒸馏
tags:
- Streaming Video Understanding
- Self-Distillation
- Multimodal LLM
- On-Policy
- Complementary Representations
one_liner: 提出 StreamDuo，用互补自蒸馏调和历史语义与实时感知冲突，提升流式视频理解
practical_value: '- 直播带货/短视频实时推荐中，历史行为与当前实时行为存在类似冲突。可借鉴互补表示思路：将历史行为序列压缩为紧凑文本摘要（如用户历史主题），保留长期偏好且不稀释对当前实时特征的注意力；当前实时行为保留原始特征以捕捉瞬时意图。

  - 在线自蒸馏框架中，设置两个教师分别负责历史与实时信号，通过证据路由动态融合到统一学生模型，可迁移到流式推荐模型的在线更新，避免单一教师视角偏差，提升长期与短期信号的平衡。

  - 工程实现上，历史侧采用轻量级文本摘要而非原始帧或全量特征，可大幅降低内存和计算开销，适合资源受限的实时推理场景；推荐系统用户序列压缩也可类似使用 LLM 生成摘要，替代保留全量序列。

  - 评估方面，专门设计流式场景下的长序列、固定内存 benchmark，可揭示模型长短期记忆权衡，推荐/广告系统可构建类似在线流式评估集，检验实时性与长期记忆的平衡。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：流式视频理解中，多数方法依赖压缩和检索历史信息，但简单仅用近期帧的基线就能匹配复杂记忆系统，质疑历史记忆的有效性。进一步分析发现，保留视觉历史虽能提升长期回忆，却会干扰实时感知，存在过去与现在的内在冲突。实验观察到，紧凑的片段字幕能有效蒸馏过去事件语义而不稀释注意力，原始近期帧则保留细粒度视觉线索用于当前感知，二者形成互补。

**方法关键点**：提出 StreamDuo，一个互补的在线策略自蒸馏框架。它构建两个特权信息视图：History teacher 基于紧凑语义字幕进行显式过去回忆，Realtime teacher 基于近期帧专注当前感知；然后通过基于证据的路由将两个教师的专门指导蒸馏到统一学生模型。

**关键结果**：在 OVO-Bench 和 StreamingBench 上，StreamDuo 大幅超越最先进的近期帧基线、流式记忆模型和在线视频代理，验证了互补自蒸馏框架的有效性。

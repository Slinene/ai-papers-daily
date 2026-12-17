---
title: 'DSpruce: Shortlist-Restricted Serial Correction for Parallel Block Speculative
  Decoding'
title_zh: DSpruce：并行块投机解码的短名单受限串行校正
authors:
- Shiyu Nagao
- Akihiro Inokuchi
affiliations:
- Kwansei Gakuin University, School of Engineering
arxiv_id: '2612.25909'
url: https://arxiv.org/abs/2612.25909
pdf_url: https://arxiv.org/pdf/2612.25909
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 推理加速 · 投机解码
tags:
- speculative decoding
- parallel block decoding
- draft tree
- LLM inference
- recurrent head
- serial correction
one_liner: 用短名单受限串行校正，在不丢全词表分布的前提下以词表无关成本构建条件草稿树，显著提升投机解码加速比
practical_value: '- 对电商导购 Agent、对话式推荐等延迟敏感 LLM 在线服务，可在不重新训练基座模型的情况下，仅附加一个小循环头做投机解码；短名单只更新
  top-M 分数，避免全词表投影，每步成本与词表大小无关，适合在 vLLM/SGLang 等推理引擎中集成，获得 1.1–1.8× 吞吐提升。

  - 该方法保持全词表分布，不因 renormalize 小候选集而抛弃 token，在温度采样 T=1 下仍有明显增益；适合生成式推荐文案、搜索 query 改写、广告标题生成等需要多样性的任务，减少采样偏差。

  - 共享一次并行 pass，只沿分支推进 recurrent state 即可构建多分支条件草稿树，无需额外训练草稿树结构；工程上可复用该 trick 降低多分支草稿验证的通信/计算开销。

  - 若业务已有定制草稿模型或短序列生成场景，可借鉴 top-M 短名单设计，用小 M 控制显存和延迟，同时保持高接受长度（论文在 N=256 下平均接受长度 >12
  tokens）。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：并行块草稿器在一个前向中预测整块未来 token，但各位置不知道前序已选 token，导致草稿冲突、验证提前失败。现有串行头恢复 token 依赖时，要么对全词表投影、成本与词表规模成正比，要么在小候选集内重归一化而丢弃其余 token。

**方法**：DSpruce 在并行草稿器上附加一个小循环头，只对 top-M 候选 token 更新分数，其余分数保持不变。因此其余 token 的最大值和归一化和可一次性并行预计算，保持全词表分布且每步成本与词表大小无关。跨分支共享单次并行 pass，只沿各分支推进循环状态即可构建条件草稿树，无需重新训练。

**结果**：在 Qwen3-4B/8B/3.5-4B 的八个 reasoning、coding、对话基准上，N=256 时平均接受长度超过 12 tokens，为 DFlash 的 2.0×、MFD 的 1.2×；Transformers 中最大加速 11.4×（1.6× MFD、1.8× DARTree），vLLM 中 7.2×（1.6× DFlash），SGLang 中 6.5×（1.1× MFD、1.6× DFlash）。

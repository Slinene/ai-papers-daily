---
title: 'Dory2.0 4B: A Looped Language Model That Teaches Itself'
title_zh: Dory2.0 4B：可循环推理的自蒸馏语言模型
authors:
- Faisal Ladhak
- Shantanu Acharya
- Adi Renduchintala
- Brian Chmiel
- Santiago Akle Serano
- Simeng Sun
- Krishna C Puvvada
- Boris Ginsburg
affiliations:
- NVIDIA
arxiv_id: '2612.47240'
url: https://arxiv.org/abs/2612.47240
pdf_url: https://arxiv.org/pdf/2612.47240
published: '2026-12-28'
collected: '2026-12-31'
category: LLM
direction: Looped LLM · 测试时计算扩展
tags:
- looped LLM
- test-time compute
- depth distillation
- self-speculative decoding
- KV cache
- adaptive-delta
one_liner: 4B 循环模型重复共享块 1–4 次，同一 checkpoint 支持多档推理预算，深度自蒸馏与 KV 缓存优化提升低算力表现
practical_value: '- 可借鉴循环-共享参数思路：用同一份 LLM 权重按请求选择 1–4 次 latent loop，在线服务可按请求难度/预算动态调整算力；电商推荐解释、召回
  query 生成等非关键低延迟场景用 1 loop，复杂 Agent 规划用 4 loops，无需多份 checkpoint。

  - 深度自蒸馏值得落地：用高 loop 输出作为低 loop 教师，再把低 loop 部署为默认在线模式；类似大模型蒸馏小模型，但同一模型蒸馏可显著提升低算力档位效果，适合降低线上平均
  latency 和成本。

  - last-loop KV caching 可直接节省显存：如果采用共享 transformer block 重复计算，仅缓存最后一个 loop 的 KV，不让
  KV 随 loop 数线性增长；对长上下文推荐/Agent 记忆场景尤其有用。

  - self-speculative decoding 用同一 checkpoint 低 loop 草稿 + 高 loop 验证，无需单独 draft 模型，可提升
  decode throughput；在电商 AI 客服、商品文案生成等高吞吐场景可考虑作为推理加速 trick。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：测试时计算通常靠更长 reasoning trace，但 token 数增大会带来 latency 和 KV cache 压力。循环/隐空间递归模型可在不增加参数的情况下重复共享 block，增加每 token 计算量。

**方法关键点**：Dory2.0 是 4B 混合模型，结合 Gated DeltaProduct 与 attention，共享 recurrent block 每 token 执行 1–4 次；adaptive-delta 学习每个 loop 中 hidden state 的移动幅度，loop conditioning 告诉 block 当前处于请求的第几个 loop；同一 checkpoint 支持多档推理预算。深度自蒸馏让多 loop 模型作为教师蒸馏少 loop 版本，提升所有 loop 档位，尤其 1 loop。推理优化包括 last-loop KV caching（KV 保持 1 loop 大小）和 self-speculative decoding。

**关键结果**：13 个 benchmark 平均分从 1 loop 43.3 提升到 4 loop 58.6，接近 9 倍总参数量模型，且输出长度减少 44%；self-speculative decoding 达到标准 4-loop 解码 1.78× 吞吐。

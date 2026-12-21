---
title: Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM
  Serving
title_zh: 面向确定性 LLM 推理的 Padding 感知自适应投机解码
authors:
- Jaeyeong Park
- Changjo Lee
- Myeonggyun Han
affiliations:
- Kyungpook National University
arxiv_id: '2612.31105'
url: https://arxiv.org/abs/2612.31105
pdf_url: https://arxiv.org/pdf/2612.31105
published: '2026-12-18'
collected: '2026-12-21'
category: LLM
direction: LLM Serving · 投机解码优化
tags:
- Speculative Decoding
- Deterministic Serving
- Fixed-Shape Execution
- LLM Inference
- Latency Optimization
one_liner: 利用固定 batch 的 padding 做投机解码，在不改变输出可复现性的前提下降低 37.9–59.6% 延迟
practical_value: '- 若业务需要严格可复现的 LLM 推理（评测、回归测试、RL 训练），可采用固定 shape 执行 + padding 位置做投机验证；在不改变
  target model 执行 shape 的前提下，不牺牲输出 token 与 log probs 一致性。

  - 电商/广告场景中低 QPS 的 LLM 调用（query 改写、意图识别、解释生成）常存在 batch 不满导致 padding 浪费；自适应选择 batch
  级 draft depth 和 per-request verification length 可以有效降低长尾延迟，H200 上端到端延迟降 37.9–59.6%。

  - 需要在线 A/B 或确定性输出时，可借鉴 committed-prefix state management 和 position-consistent token
  selection，把投机解码集成进 serving 而不破坏可复现性。

  - 工程上可复用其 cost/acceptance 预测思路：在固定容量中动态决定把多少 padding 位置分配给 draft tokens，避免投机开销反噬。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

动机：固定 shape 执行通过保持不同 batch 下 target model 执行条件一致来实现可复现 LLM 推理，但 active batch 小于固定容量时，预留 token 位置被 padding 浪费。

方法：提出确定性 LLM serving 系统，在不改变 target 执行 shape 的前提下，把 padding 位置复用于 speculative verification。系统预测 candidate acceptance 与 decoding-round cost，联合选择 batch 级 draft depth 和 per-request verification length，在期望 token 进度与投机开销之间取得平衡。通过固定 shape 验证、position-consistent token selection 和 committed-prefix state management 保证跨 decoding round 的可复现性。

结果：在 NVIDIA H200 + Qwen3-32B 上，相对 CoRun，1–5 QPS 下平均端到端延迟降低 37.9–59.6%，平均每输出 token 时间降低 25.0–47.2%；代表性负载下 forward-execution decode efficiency 提升 1.53×。不同 batching 和 speculation 条件下，输出 token 序列与所选 token 的 log probabilities 保持一致。

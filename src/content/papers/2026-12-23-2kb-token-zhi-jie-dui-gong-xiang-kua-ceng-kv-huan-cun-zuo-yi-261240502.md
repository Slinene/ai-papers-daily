---
title: 'The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache'
title_zh: 2KB Token：直接对共享跨层 KV 缓存做注意力
authors:
- Lucian Bicsi
affiliations:
- Hashgrid
- University of Bucharest
arxiv_id: '2612.40502'
url: https://arxiv.org/abs/2612.40502
pdf_url: https://arxiv.org/pdf/2612.40502
published: '2026-12-23'
collected: '2026-12-26'
category: LLM
direction: LLM 长上下文 KV cache 压缩与推理加速
tags:
- KV cache
- quantization
- long-context
- LLM serving
- attention kernel
- inference
one_liner: 将单 token 所有层 KV 压缩为共享 2KB int4 code，直接 attention 不重建 bf16，64–72×压缩近无损
practical_value: '- 线上用 4B/8B LLM 做长历史推荐、Agent memory 或长上下文 RAG 时，可优先考虑 per-token
  shared cross-layer KV 压缩，而不是逐层量化；在 24GB L4 上并发 batch 可从 4 提到 64，显著扩大吞吐。

  - 训练时只学轻量线性 encoder/decoder，冻结主模型权重，用 self-distilled KL healing 几小时单卡即可完成，适合业务快速验证与上线。

  - 推理实现上不要 unpack 回 bf16，直接在 Triton fused kernel 里读 int4 code 做 attention；每层只读 depth-local
  cyclic slice，能进一步降低 HBM 流量。

  - 可与 SnapKV 叠加做到 1KB/token（144×）且无精度损失，在长上下文 Agent/检索增强场景中先 evict 再压缩，可进一步放大 batch
  和 QPS。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：长上下文 LLM 推理受 KV cache 内存瓶颈限制。Qwen3-4B 在 bf16 下每 token KV 占 147KB，24GB GPU 只能并发 4 条 32k 序列；即使 cache 能放下，每个生成 token 都要从 HBM 读取 GB 级数据，计算资源大量闲置。逐层量化与 token eviction 存在容量、精度、速度的取舍。

**方法关键点**：将单个 token 所有层的 K/V 压缩为一个共享 2KB int4 code，压缩比 64–72×。在 fused Triton kernel 中直接对 code 做注意力，不解压回 bf16；每层只读取 code 的 depth-local cyclic slice，使每层内存流量比 bf16 低 2.67×。模型权重冻结，只训练轻量线性 encoder/decoder，通过 self-distilled KL healing 离线恢复精度，单卡几小时可完成。

**结果**：在 Qwen3-4B 与 Llama-3.1-8B-Instruct 上，8 任务 LongBench 保留 98.8–99.3% bf16 精度；32k RULER needle retrieval 与 bf16 打平；叠加 SnapKV 后达到 1KB/token（144×）且无精度下降。单张 24GB L4 上 decoding 比 FlashDecoding bf16 更快，比重建逐层 K/V 快 7.9–9.0×；并发 batch 扩大 21–32×，最高支持 64 条 32k 并发序列、缓存超 2M token，峰值吞吐提升 2.0–5.25×。

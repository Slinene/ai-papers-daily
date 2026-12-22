---
title: 'RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context
  Alone'
title_zh: RAPID：仅凭上下文实现极致KV缓存压缩且质量近无损
authors:
- Yuval Shemla
- Eldar Kleiner
- Edo Liberty
- Alexandr Andoni
affiliations:
- Columbia University
- SailPoint
- Pinecone
- Google
arxiv_id: '2612.32443'
url: https://arxiv.org/abs/2612.32443
pdf_url: https://arxiv.org/pdf/2612.32443
published: '2026-12-19'
collected: '2026-12-22'
category: LLM
direction: LLM 推理 · KV cache 压缩
tags:
- KV cache compression
- long-context serving
- second-order optimization
- quantization
- layer-wise distillation
- inference efficiency
one_liner: RAPID仅凭上下文二阶误差建模，20倍KV缓存压缩下LongHealth/RULER质量近无损
practical_value: '- 在长上下文推荐/Agent 场景（用户行为序列、工具调用历史、RAG 检索结果拼接）可直接应用 RAPID++ 的离线压缩：压缩只依赖上下文本身，不依赖训练数据或额外模型权重，适合在线前对单个
  context 做一次性压缩。

  - 采用二阶误差模型指导预算分配：跨层、per-token、per-dimension 的 rank 和 precision 分配可迁移到自家长 prompt
  压缩，避免均匀压缩导致关键层/关键 token 的注意力误差。

  - 对 MoE 和 MLA 两种主流高效结构均验证有效；实际部署长上下文 MoE 服务（如广告/电商大模型）时，可优先采用该方案降低 KV cache 显存与带宽。

  - 工程上 H200 对 120B MoE 64K context 压缩 20 倍耗时 153s，若对实时性要求高，可考虑离线/异步压缩或对长会话历史分段压缩。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：长上下文模型 serving 中 KV cache 是显存与带宽瓶颈，现有压缩算法难以同时满足保持生成质量、快速压缩且无需重训练、达到 10 倍以上压缩率。

**方法关键点**：RAPID 组合逐层隐表示、跨层预算分配、per-token 维度降维、per-dimension 量化，并仅用上下文中的 query 向量做层内优化。其表示与预算分配源自对注意力输出在未压缩 cache 附近的二阶误差模型。无需训练数据，只需读取上下文并利用每层注意力投影。

**关键结果**：在 Qwen3-4B、Llama-3.1-8B、GLM-4.7-Flash（MLA）和 GPT-OSS-120B（MoE）上，20 倍压缩下，RAPID++ 在 LongHealth 和 RULER 上三模型与原 cache 质量差不超过 1 分，第四模型差不超过 2.3 分；H200 上对 GPT-OSS-120B 64K context 压缩 20 倍耗时 153 秒。

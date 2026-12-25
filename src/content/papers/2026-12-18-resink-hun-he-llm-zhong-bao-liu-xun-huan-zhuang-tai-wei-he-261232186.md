---
title: 'ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM'
title_zh: ReSink：混合 LLM 中保留循环状态为何破坏注意力汇聚点
authors:
- Mingfei Lu
- Xixuan Hao
- Zinuo Li
- Xichong Zhang
- Zhuo Cai
affiliations:
- University of Technology Sydney
- The Hong Kong University of Science and Technology (Guangzhou)
- The University of Western Australia
- The Hong Kong University of Science and Technology
arxiv_id: '2612.32186'
url: https://arxiv.org/abs/2612.32186
pdf_url: https://arxiv.org/pdf/2612.32186
published: '2026-12-18'
collected: '2026-12-25'
category: LLM
direction: 混合 LLM 长上下文推理与 KV cache 优化
tags:
- Hybrid LLM
- Attention Sink
- KV Cache Eviction
- Long Context
- Training-Free
one_liner: 揭示混合大模型保留循环状态会抹掉边界 attention sink，提出零状态评估边界 token 的免训练修复规则
practical_value: '- 在电商/广告/Agent 场景部署混合架构 LLM（如 Mamba2+Attention）做长上下文任务时，若配合 KV cache
  驱逐策略，需警惕循环状态保留导致 attention sink 消失，进而引发重复生成或状态漂移。可先做小规模诊断：检查边界 token 在零初始线性状态下的
  sink key/value 是否被跨驱逐边界的循环状态抹掉。

  - ReSink 的免训练规则实现简单：只用零初始线性状态评估当前边界 token，其余 token 继续使用前缀循环状态。该规则可无缝接入现有 vLLM/SGLang
  服务框架，不需要额外 KV 槽位或特殊 token。对线上长会话 Agent、长视频理解、长链 CoT 推理等场景，能抑制重复循环并提升有效吞吐。

  - 注意 ReSink 针对的是混合 LLM 中 softmax attention 层的 sink 机制，对纯 Transformer 的 zero-value
  virtual sink 方案在混合模型上会因下游循环层依赖非零 sink value 而失效。若现有推理栈里有虚拟 sink 或 pinned sink 的补丁，迁移到混合模型前需要重新验证。

  - 对于需要超长上下文（1M token）的搜索广告日志分析、用户行为序列建模或 RAG 文档检索，ReSink 提供了一种低开销（<0.7% 延迟）的稳定化手段，可作为长上下文部署的默认配置候选。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：混合 LLM 将固定大小线性循环层与 softmax attention 交错，以约束长上下文 KV-cache 内存。但在驱逐历史 KV 的同时保留有效循环状态，会导致混合模型陷入严重重复循环，而纯 attention 模型保持稳定。此前 sink 修复方案在混合模型上失效，机理不明。

**方法关键点**：
- 在 9 个混合模型家族上发现：零初始线性状态会把任意边界词映射到共享 sink key 和非零 sink value；跨驱逐边界携带短卷积或循环状态会抹掉这一触发器，逐层消除边界 sink。
- 下游循环层也依赖该非零 sink value，因此纯 Transformer 上有效的 zero-value virtual sink 会在混合模型中引起状态漂移。
- 提出 ReSink，免训练规则：仅用零线性状态评估边界 token，同时将前缀状态传递给后续 token。
- 无需额外 KV 槽、特殊 token，避免固定 sink 上的 RoPE 漂移，延迟开销低于 0.7%。

**关键结果**：
- 在 7 种 KV 驱逐策略、3 种稀疏路由器、长视频 QA 和 CoT 推理中，ReSink 一致优于先前 sink 修复方法，且不占用额外 KV 槽。
- 在 1M token 长度上保持稳定困惑度与无循环生成，可直接集成到未修改的 vLLM 和 SGLang，显著提升有效 goodput。

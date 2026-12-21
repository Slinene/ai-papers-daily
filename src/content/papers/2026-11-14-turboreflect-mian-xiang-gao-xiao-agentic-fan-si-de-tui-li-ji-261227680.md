---
title: 'TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection'
title_zh: TurboReflect：面向高效 Agentic 反思的推理基础设施优化
authors:
- Ruixuan An
- Zeyu Zhang
- Xinxin Tang
- Dong Gong
arxiv_id: '2612.27680'
url: https://arxiv.org/abs/2612.27680
pdf_url: https://arxiv.org/pdf/2612.27680
published: '2026-11-14'
collected: '2026-12-21'
category: Agent
direction: Agentic Reflection 推理优化
tags:
- Agentic Reflection
- KV Cache
- Speculative Decoding
- Inference Optimization
- LLM Serving
- PD Disaggregation
one_liner: 将反思程序作为整体做 KV cache 复用与自适应投机解码，最高降 3.1× 成本、5.2× 解码延迟
practical_value: '- 对生成→反馈→改写等多阶段 Agent 工作流，不要每个 stage 独立请求，可把共享前缀的 KV cache 原位复用，后续
  stage 从上一 stage cache 继续，省 prefilling 成本；在 vLLM 等框架里需要以 program 为单位调度。

  - 同时开启 speculative decoding 和 KV cache 量化时，验证时间可能抵消加速；可在部署机器上实测 verification time，动态调整
  draft length，避免盲目开启。

  - 推理集群可做 locality-aware P/D disaggregation：优先调度到持有该上下文 KV cache 的 instance，兼顾相对
  decode latency 预算 δ；对电商/推荐中常见的多轮改写、多 Agent 反思链路尤其有效。

  - 若业务中有长上下文、多轮生成-评价-改写（如商品文案生成、query 改写、广告创意多轮评审），TurboReflect 的无训练、模型无关思路可直接迁移；即使
  vLLM 已开原生投机解码/量化/P-D 分离，仍可再降 2.7× 成本。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：Agentic reflection 通过 generation-feedback-refinement 链提高 LLM 可靠性，但推理成本成倍。现有推理引擎将每阶段作为独立请求，共享上下文重复 prefill；KV cache 量化虽加速冗余 decode，但验证时间部署相关可能抵消收益。

方法关键点：
TurboReflect 无训练、模型无关，把 reflection program 作为整体加速。对应两个挑战：
1) program-level context reuse：后续 stage 从上一 stage 的 KV cache 原位 resume；KV cache 量化使更多上下文驻留；locality-aware prefill-decode (P/D) disaggregation 优先调度到持有上下文的 instance，并受相对 decode latency 预算 δ 约束。
2) adaptive draft length：根据部署上测量到的 verification time 设置投机解码 draft 长度。

结果：
在内部 LongBench-Internal 基准、4 个模型（latent, grouped-query, hybrid attention）上，相对 vLLM，成本最高降低 3.1×，decode latency 最高降低 5.2×；即使 vLLM 打开原生 speculative decoding、KV cache quantization、P/D disaggregation，TurboReflect 仍最高降低成本 2.7×，同时保持任务性能。

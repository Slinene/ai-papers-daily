---
title: 'Tangra: Adaptive Bidirectional Activation Compression for Attention-FFN Disaggregated
  MoE Serving'
title_zh: Tangra：面向注意力-FFN解耦MoE推理的自适应双向激活压缩
authors:
- Johnson Umeike
- Lindsey Song
- Shubh Sharma
- Bahar Asgari
arxiv_id: '2612.50965'
url: https://arxiv.org/abs/2612.50965
pdf_url: https://arxiv.org/pdf/2612.50965
published: '2026-12-31'
collected: '2027-01-02'
category: LLM
direction: LLM MoE 推理服务 · 激活压缩
tags:
- MoE
- activation compression
- serving
- quantization
- latency optimization
one_liner: 双向逐step精度压缩与在线速率控制器，降低MoE解耦推理延迟而不损质量
practical_value: '- 若业务采用注意力/FFN分离部署（如 prefill/decode 分离或跨 GPU pool），可对前向激活和专家返回激活采用非对称量化：前向通常可更低
  bit，返回需更高 bit，结合 Hadamard 旋转抑制离群值，能显著降通信延迟。

  - 将量化/反量化融合进现有 residual-add 或 RMSNorm kernel，并把逆旋转矩阵折叠进权重，可做到运行时每步动态切精度且几乎零开销，适合线上按
  step 类型自适应。

  - 借鉴 step-bucketed rate controller：按 decode-only 与 chunked prefill 的 payload 大小分桶，在线选择精度对，在质量预算内最小化
  TPOT；对推荐/Agent 中 prompt 长度波动大的推理服务尤其有用。

  - 如果 MoE 模型通信是瓶颈，固定 6-bit 压缩相比 BF16/FP8 有可观 TPOT 增益且精度损失小，可作为默认压缩档位尝试。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：Attention-FFN disaggregation (AFD) 将 MoE 模型的 attention 与 FFN 分到不同 GPU pool，层间激活跨网络传输成为延迟瓶颈。已有压缩方案要么只压前向路径，要么固定单一精度，忽视了前向与返回方向量化误差容忍不对称，以及 decode-only 与 chunked prefill 之间 payload 大小最大 32 倍的波动。

**方法关键点**：Tangra 由 Riptide 双向边界 codec 和在线 step-bucketed rate controller 组成。Riptide 独立配置前向与返回精度，将注意力侧的编码/解码融合进现有 residual-addition 和 RMSNorm kernel，并施加 Hadamard 旋转，其逆矩阵在加载时折叠进 FFN 输入权重，使每步切精度无额外开销。在线控制器按 step 类型和大小的桶进行延迟 profiling，在用户质量预算内选择最小化延迟的精度对。

**关键结果**：固定精度 Riptide 相对 BF16，中位 TPOT 最高降低 2.2 倍，输出 token 吞吐最高提升 2.03 倍，多数设置下端到端精度无统计显著下降。相比 DeepEP 的仅前向 FP8 codec，Riptide 在 8 bits 和 6 bits 下 TPOT 分别降低最高 1.42 倍和 1.76 倍。生产对话 trace 上，速率控制器与固定 6-bit 传输延迟相差 4% 以内，同时校准质量成本降低 7.8 倍。

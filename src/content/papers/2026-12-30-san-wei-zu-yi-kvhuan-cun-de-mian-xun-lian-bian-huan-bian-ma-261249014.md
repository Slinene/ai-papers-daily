---
title: 'Three Bits Are Enough: Training-Free Transform Coding of the Key-Value Cache'
title_zh: 三位足矣：KV缓存的免训练变换编码
authors:
- Juan Aparicio
- Xavier Barber
- Juanjo Milla
affiliations:
- Miguel Hernández University
- Milmoh S.L.
arxiv_id: '2612.49014'
url: https://arxiv.org/abs/2612.49014
pdf_url: https://arxiv.org/pdf/2612.49014
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM 推理 · KV cache 压缩
tags:
- KV cache
- training-free
- transform coding
- LLM inference
- memory compression
- quantization
one_liner: 提出免训练变换编码 FaP，3 bits 下保持 73-83% LongBench 答案与未压缩一致，胜出 AATC 等基线
practical_value: '- 面向电商/Agent 的长上下文 LLM 服务，FaP 的 3-bit KV cache 压缩可将缓存内存从 fp16 降到约
  0.19 倍，且 LongBench 答案一致率 73-83%，适合作为在线推理的内存优化 baseline；

  - 压缩时按 token 类型（attention sink、分隔符、普通内容）分别学习 PCA 基，比单一量化更稳；在处理电商用户行为序列/商品描述等高度模板化文本时可借鉴这种“分层/分类型先统计再压缩”的思路；

  - 对 keys 采用 RoPE 兼容坐标并用量子使用度加权失真，意味着压缩注意力状态要保留位置和实际注意力模式，避免只做逐元素误差最小化；在 Agent 多轮记忆或召回排序的
  KV offload 中可复用；

  - 元数据必须计入 bit budget，否则低 bit 下会显著掉点；工程实现时可用 Lagrangian 分配 0-8 bit，按实际 byte buffer
  做 bit-identical 解码，兼容内存分层/共享缓存架构。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：长上下文推理中 KV cache 主导内存，且越来越多跨内存层存储与共享；现有量化/变换编码在低 bit 下对 token 统计差异（attention sinks、分隔符、普通内容）处理单一，精度不足。

**方法关键点**：
- 提出训练-free 变换编码 FaP：按层学习多个主成分基，每个 token 选择重建误差最小的基；
- keys 在 RoPE 兼容坐标中编码，并按 query 使用方向加权失真；
- 每个系数分配 0–8 bit，用 Lagrangian 规则在 bit budget 内最小化失真，所有元数据计入预算；
- 对比 5 个已发表方法，使用相同 prefill、校准数据和 bit 核算。

**关键结果数字**：
- 3 bits 下 FaP 保持 73–83% LongBench 答案与未压缩模型一致，AATC 为 58–76%；Holm 校正后每模型显著；在 2.7 bits 和 chunked prefill 下仍显著；
- 与 4 个 3–3.5-bit baseline（KVTC、WUSH-KV、KIVI-style、Hadamard-int3）比较 20 次全胜；
- 官方 LongBench 分数与未压缩及 FP8 无显著差异，但 FP8 内存多 2.7 倍；RULER 4k–32k tokens 相差 0.6 分以内；
- 实际 byte buffer 在 3.0 bits/element 下 bit-identical 解码，resident cache 为 fp16 的 0.19。

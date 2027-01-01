---
title: Understanding the Principles and Techniques of Efficient LLM Inference
title_zh: 高效 LLM 推理的原理与技术解析
authors:
- Zhenyu Wang
- Shahriar Nirjon
affiliations:
- University of North Carolina at Chapel Hill
arxiv_id: '2612.51084'
url: https://arxiv.org/abs/2612.51084
pdf_url: https://arxiv.org/pdf/2612.51084
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM 高效推理与异构计算
tags:
- LLM inference
- heterogeneous computing
- prefill-decode handoff
- KV cache
- kernel design
- scheduling
one_liner: 建立 prefill-decode 阶段切换处理器的 handoff threshold 分析框架，并在 20 个配置上验证其有效性
practical_value: '- 在端侧或异构设备部署 LLM 服务时，可依据 prompt 长度动态选择 prefill 用 GPU、decode 用 CPU，参考
  handoff threshold 建立切换规则，降低端到端延迟。

  - 采用 chunked prefill 平衡首 token 延迟与整体吞吐，适合需要快速首响应的推荐解释生成或 Agent 交互场景。

  - KV cache 压缩的实际收益高度依赖 kernel 实现，工程落地时需结合具体计算核评估，不能只看理论压缩比；数值精度同样影响处理器选择。

  - 若使用 speculative decoding 或 batch 调度，建议对吞吐量不确定性预留安全阈值，避免策略在负载波动下失效。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

动机：LLM 推理分为 prefill 和 decode 两阶段，不同硬件上各有优势（例如同一手机上 GPU 处理 prompt 更快，CPU 生成后续 token 更快），但缺少系统指导何时切换处理器以降低端到端延迟。

方法关键点：通过建模计算与内存流量，推导 handoff threshold——低于该阈值时切换处理器有利；考虑固定输出长度和线性增长的切换延迟，分析有利的 prompt 长度范围；对输出长度预测误差和吞吐量不确定性进行鲁棒性分析，推导最坏情况下的 handoff threshold。进一步将分析关联到权重表示、计算 kernel、内存管理、speculative decoding 和调度等技术。

关键结果：在 20 个模型-设备配置上，19 个在标称条件下具有正 handoff 阈值，16 个在 ±5% 吞吐变化下仍保持正阈值；数值精度影响处理器选择，kernel 设计决定 KV cache 压缩的实际收益，chunked prefill 能有效平衡首 token 与后续 token 延迟。

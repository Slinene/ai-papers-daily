---
title: 'Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models'
title_zh: 循环语言模型中的 KV 缓存复用：强读者未必是强写者
authors:
- Mengqi Li
- Xiao Li
affiliations:
- The Chinese University of Hong Kong, Shenzhen
arxiv_id: '2612.41143'
url: https://arxiv.org/abs/2612.41143
pdf_url: https://arxiv.org/pdf/2612.41143
published: '2026-12-24'
collected: '2026-12-26'
category: LLM
direction: 循环 Transformer · KV cache 前缀优化
tags:
- Looped LLM
- KV cache
- prefix caching
- read-write policy
- inference optimization
- vLLM
one_liner: 解耦循环 Transformer 的 KV 读/写策略，证明强读者可弱写，并提出类键前缀与只读终端复用加速推理
practical_value: '- 在推荐/广告中部署 looped 或层复用 LLM（商品文案、query 补全等）时，不能只在他人构建的 KV cache
  上评估读策略：hidden state 跨 pass 会重塑后续写入，导致自建 cache 与 benchmark 结果反转，必须覆盖实际自建 KV 的测试。

  - 使用 vLLM 服务时，为不同读/写策略或循环深度显式加 key 前缀（class-keyed prefix），避免不同策略共用前缀产生 silent corruption；短文本高并发场景（8-token
  replies）可将 8K serving 时间减半。

  - RTR-RO 让一个训练深度的 prefix 跨多个循环深度共享，prefill 加速 2.97 倍，12 passes 显存从 72 GiB 降到 24
  GiB，适合低显存批量生成广告文案、搜索建议。

  - 读依赖追踪给出的 copy bounds、prefix classes 可作为 cache 命中策略设计依据：短 prompt + 短 reply 时优先做
  prefix 复用和少量 pass 的终端重用，而不是盲目增加循环深度。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**：循环 Transformer 通过每 token 多 pass 复用层来模拟更深模型，但每次 pass 都会写新的 KV。读取早先 KV 并传递 hidden state，即使被丢弃的 pass 也会重塑后续写入，导致读策略与写策略强耦合。以往只评估读策略可能高估或误判实际效果。

**方法关键点**：在 frozen Ouro 和 ARLoop 上将读/写角色分离：定义 KV 读策略（如 1133、1222，表示每 pass 读取哪个过往 pass 的 KV）和写策略，分析 hidden state 跨 pass 传播。通过追踪读依赖，得到精确的 prefill 关键路径（线性于 prompt 长度并含 lookahead）、copying bounds，以及 2^R−R−1 个双槽策略对应 2R−3 个前缀类。在 vLLM 中实现 class-keyed prefixes 防止不同策略混用前缀导致的 silent corruption，并提出 read-only terminal reuse (RTR-RO) 让一个 trained-depth prefix 跨深度共享。

**关键结果**：Ouro-1.4B 上，half-KV 策略 1133 在 Ouro 自己的 cache 上比 1222 高 4.4 个 MMLU-Pro 点，但各自构建 cache 后反转，落后 8.0 点；ARLoop 上配对一方的写与另一方的读超过两者，且变化能通过未读 pass 传播到生成和对话。vLLM 中 class-keyed prefixes 将 8K serving 时间在 8-token replies 上减半（256 tokens 时为 1.04 倍）；RTR-RO prefill 加速 2.97 倍，12 passes 显存从 72 GiB 降至 24 GiB，并揭示额外 pass 何时超过 native depth。

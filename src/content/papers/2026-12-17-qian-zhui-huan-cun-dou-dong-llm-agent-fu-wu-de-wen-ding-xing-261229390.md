---
title: 'Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent
  Serving'
title_zh: 前缀缓存抖动：LLM Agent 服务的稳定性极限与准入控制
authors:
- Akshat Valse
- Mahdi Samani
- Ali Jannesari
affiliations:
- Iowa State University
arxiv_id: '2612.29390'
url: https://arxiv.org/abs/2612.29390
pdf_url: https://arxiv.org/pdf/2612.29390
published: '2026-12-17'
collected: '2026-12-18'
category: Agent
direction: 前缀缓存稳定性与准入控制
tags:
- KV cache
- prefix caching
- admission control
- LLM serving
- thrashing
- multi-turn agents
one_liner: 证明 FCFS 下前缀缓存在超 all-miss 吞吐时必然抖动，并提出并发准入控制恢复命中
practical_value: '- 部署多轮 LLM Agent（如导购、客服、推荐解释）时，把引擎关闭 prefix cache 的 all-miss 吞吐作为稳定负载上限；超过后若不做准入控制，FCFS
  会迅速进入缓存抖动、队列线性增长，直接导致 20x+ 延迟放大。设置并发会话数上限即可避免。

  - 当流量突增导致过载，优先尝试 pausing cap（暂停新请求而非丢弃），能在不损失吞吐的前提下恢复 KV 命中率；若对 on-time goodput
  敏感，可做 shedding/parking，牺牲少量请求换取整体延迟达标。

  - 多副本部署时不要用 load-aware escape routing 把超载请求转发给其他副本，否则一个副本的过载会污染全部副本的 prefix cache；应每个副本独立限流（per-replica
  cap）或使用 pooled n* gating，保持集群级缓存命中。

  - 上线前压测应包含短时突发（如 1 分钟 200 session）而非只看平均 QPS，因为突发即使总量不高也会触发不可逆的缓存 thrashing；可参考论文的恢复边界
  1.0055× all-miss 速率来设定告警阈值。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

## 动机
多轮 LLM Agent 每轮重发增长上下文，依赖 GPU prefix cache 跳过重复 prefill。当到达率超过引擎 all-miss（缓存禁用）吞吐时，稳态服务要求高 KV cache 命中率，但 FCFS 调度下短时突发即可引发缓存抖动。

## 方法关键点
在 SGLang/vLLM 上复现：200 个 session 的 1 分钟突发使 KV cache 命中几乎归零并持续到运行结束；在 FCFS/LRU 排队模型中证明稳定性阈值等于 all-miss 容量，与命中成本无关：低于阈值 follow-ups 命中，高于阈值命中停止、队列线性增长。提出并验证准入控制：有界并发、pausing cap、shedding/parking，以及 processor sharing 下的 pool-sized non-pausing cap n*。多副本场景中 load-aware escape routing 会把过载扩散到全部副本。

## 关键结果
- 无准入控制时，median session latency 放大 20.8–35.4×，uncached prefill tokens 放大 9.5–25.9×。
- post-surge 恢复边界定位在 all-miss 速率的 1.0055×（置信区间 [0.9709, 1.0371]），与深层队列实测 1.019 一致。
- 有界并发在 30/30 次运行中防止抖动；pausing cap 在 A100/A40/TP4 32B 全部恢复命中。
- 多副本中 per-replica cap 保持全集群命中，而 escape routing 使 median latency 放大 13.7×、uncached prefill 放大 7.8×。

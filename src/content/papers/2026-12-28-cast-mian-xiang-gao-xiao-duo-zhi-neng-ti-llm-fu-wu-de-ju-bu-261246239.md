---
title: 'Cast: Locality-Aware Co-location for Efficient Multi-Agent LLM Serving'
title_zh: Cast：面向高效多智能体 LLM 服务的局部性感知共置
authors:
- Seungjae Lim
- Sukmin Cho
- Sumin Lee
- Youngjin Kwon
arxiv_id: '2612.46239'
url: https://arxiv.org/abs/2612.46239
pdf_url: https://arxiv.org/pdf/2612.46239
published: '2026-12-28'
collected: '2026-12-31'
category: MultiAgent
direction: 多智能体 LLM 服务部署优化
tags:
- Multi-agent serving
- KV cache
- MoE
- Co-location
- Prefix reuse
one_liner: 通过 agent 共置决策联合优化前缀 KV 复用、prefill 和 MoE expert 共享，降低多智能体 LLM 服务延迟最高 44%
practical_value: '- 多 agent 电商导购/客服系统：可按 agent 角色（如意图识别、商品检索、对话生成）进行共置分组，利用相同 system
  prompt 的前缀 KV 复用，降低 token 成本和首字延迟。

  - 若生成式推荐或对话系统使用 MoE 模型（如 Qwen-MoE / Mixtral），将调用模式相似的 agent 共置到同一实例，可提高 expert 权重共享，减少参数加载与计算开销。

  - 工程实现时建议维护 agent profile（prompt/输出长度、调用间隔），构建轻量成本模型预测前缀缓存命中率和 missed-prefill 需求，定期动态调整实例分组，而非静态绑定。

  - 注意缓存竞争：把 KV 流量差异大的 agent 放一起可能导致长间隔 agent 前缀被驱逐；应基于 predicted prefix survival
  安排共置。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：多智能体系统反复调用可识别 agent 且上下文不断增长，存在大量前缀 KV 复用机会；但复用能否命中取决于同一服务实例上其他 agent 的 KV 流量，未命中前缀会引入 prefill 延迟；MoE 模型下分组还影响 expert 权重共享。

方法关键点：Cast 基于可复用的 agent profile 构建成本模型，联合预测前缀保留、missed-prefill 需求与 shared step time，决定哪些 agent 共置到 serving-level agent groups；运行时可根据工作负载变化动态调整 placement，同时保留可复用 KV。

关键结果：在四个多智能体工作流上，相对 Agentix，平均调用延迟降低最多 44%，平均任务完成时间降低最多 42%。

---
title: 'EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens
  and Screenshots'
title_zh: EchoCUA：通过 Token 与截图无损推测加速计算机使用 Agent
authors:
- Xiangru Jian
- Zhiang Wu
- Lingwei Gu
- Wei Pang
- Jimmy Lin
- Hong Zhang
affiliations:
- University of Waterloo
arxiv_id: '2612.47105'
url: https://arxiv.org/abs/2612.47105
pdf_url: https://arxiv.org/pdf/2612.47105
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Agent 执行加速 · 投机解码与等待复用
tags:
- Computer-Use Agents
- Speculative Decoding
- Multimodal LLM
- GUI Automation
- Latency Optimization
- Lossless Acceleration
one_liner: 通过历史响应与候选截图的无损投机推理，将 CUA 任务时间减少最高 53.8%
practical_value: '- 业务 Agent 大量重复生成商品属性、操作序列或 JSON 片段，可借鉴 EchoTree：缓存历史响应中的高频 continuation，与轻量
  draft model 组合成 speculation tree，在单次 forward 中验证，不改原模型权重即可做到无损加速。

  - 动作执行后的固定 sleep 很浪费 GPU，可换成自适应视觉稳定检测：页面/界面一旦稳定就截图并启动下一轮 prefill 或推测，电商 RPA、浏览器
  Agent、广告落地页判断等场景能直接压缩端到端延迟。

  - 把等待期用于预填充共享上下文（系统提示、历史 action、工具 schema）和候选页面/截图的推测推理，能充分利用闲置 GPU，适合多轮 Agent 交互和页面跳转频繁的流水线。

  - 无损是关键卖点：推测解码组织得当不会牺牲任务成功率，适合内部 Agent 流水线先做 A/B，再逐步推广到线上低风险场景。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：Computer-use agents 每步都要调用多模态 LLM 理解截图并决定 GUI 动作，但解码输出存在大量重复 token，且动作后必须等待界面更新，导致 GPU 闲置、端到端延迟很高。

**方法**：EchoCUA 用两个机制做无损加速。解码阶段，EchoTree 将历史响应中检索到的候选 continuation 与轻量 draft model 输出合并成一个 speculation tree，在单次 forward pass 中统一验证，减少重复内容的逐 token 生成。动作后阶段，EchoWait 使用自适应视觉稳定判断截图何时真正可用，及时释放截图；同时并发预填充共享上下文，并对候选截图启动推测性推理，把等待时间转化为有用计算。

**结果**：在 OSWorld 和 MobileWorld 上，EchoCUA 相对 autoregressive baseline 获得 1.55×–3.09× 的解码加速，端到端任务时间降低 39.7%–53.8%，且任务成功率保持不变。

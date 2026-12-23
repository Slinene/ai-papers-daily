---
title: Intellect-4
title_zh: Intellect-4：面向长时程 Agent 任务的 284B MoE 开源模型与后训练栈
authors:
- Prime Intellect Team
- Konstantin Ntounas
- Mika Senghaas
- Daniel Auras
- Phi Nguyen
- Fares Obeid
- Garrett Goon
- Florian Brand
- Seth Karten
- Sebastian Müller
affiliations:
- Prime Intellect
arxiv_id: '2612.35428'
url: https://arxiv.org/abs/2612.35428
pdf_url: https://arxiv.org/pdf/2612.35428
published: '2026-12-20'
collected: '2026-12-23'
category: Agent
direction: Agentic RL 后训练与推理协同设计
tags:
- Agentic RL
- MoE
- RLM
- Post-training
- Long-horizon agent
- Open-weight
one_liner: 开源 284B MoE 模型，以 RLM 原生方式训练，在 14 个 Agentic 基准中 13/14 超越同底座 DeepSeek-V4-Flash-0731
practical_value: '- 异步 RL 解耦架构可借鉴到长会话搜索/导购 Agent 训练：trainer、inference、environment
  各自独立扩展，配合 rollout store 和 pass-by-reference，避免慢 rollout 拖垮整体吞吐；对电商客服、商品调研等长任务尤其适合。

  - RLM 原生程序化工具调用值得迁移：模型只暴露 `ipython` 和 `wait`，其他工具通过 Python 函数调用，单步内可写循环、并行执行多个工具/子代理，将中间结果存在变量而非
  context，能大幅降低搜索推荐 Agent 的 token 消耗与延迟。

  - Renderer 的结构化 token 序列与环境/代理隔离可直接用于客服/购物助手防 prompt injection：商品描述、用户评论即使包含恶意内容，也无法注入控制结构，提升安全性和稳定性。

  - 上下文压缩 + 子代理委派可复用到超长推荐对话：快满窗口时自动生成 handoff summary 并在新 context 继续，旧历史磁盘可查，避免超窗丢信息；子代理并行处理候选商品也可以减少主上下文负担。

  - 多轮 Agent 推理的 KV 优化很有价值：sticky session + 双向 KV transfer 复用约 99% prompt tokens，输出吞吐达
  vLLM 默认 3.37×，对线上推荐/搜索 Agent 的推理成本优化直接可用。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**
开放权重模型在长期 agentic 工作上的能力不只取决于预训练，更依赖后训练数据、执行环境、Agent harness 与 RL 基础设施的协同设计。但多数开源模型只发布权重，后训练系统封闭，难以复现。Intellect-4 试图补齐这一环。

**方法关键点**
- 模型：基于 DeepSeek-V4-Flash-Base（284B 总参数 / 13B 激活的 MoE，1M context），用 SFT + 异步 RL 两阶段后训练。
- 数据：Data Factory 自动化生成/校准任务；SFT 5.2M 序列（74B tokens，训练 136B tokens）；RL 约 21,400 个可验证任务，超过 500 万 rollouts、0.6T tokens。
- Harness：在 Prime Agent / nano-rlm 中训练为递归语言模型（RLM），提供持久 IPython kernel、程序化工具调用、子代理生成/委派、事件驱动 sleep/wake、上下文压缩，突破固定 context 限制。
- 训练栈：prime-rl 异步 RL 完全解耦 trainer / inference / environment；推理侧 disaggregated prefill/decode，双向 KV transfer 复用约 99% prompt tokens，输出吞吐达 vLLM 默认配置的 3.37 倍；MoE 用 Mega MoE + LLEP，MXFP8 QAT + stochastic rounding；R3 路由回放降低 trainer-inference mismatch KL。
- Renderer：结构化 token 序列将环境内容与 agent 输出隔离，支持增量追加、防 prompt injection。

**关键实验**
在 14 个 agentic 基准（软件工程、知识工作、frontier agents）对比 DeepSeek-V4-Flash-0731（同底座）和 4 个开源模型。Intellect-4 在 13/14 套件上超过 DeepSeek-V4-Flash-0731，在 7 个套件上排名第一；整体分数-成本曲线定义 Pareto 前沿。跨 harness 评估固定权重，原生运行在 Prime Agent 内时，通过率-成本也优于外部 harness。

**最值得记住的一句话**
模型与 agent harness 共训有直接收益：把 RLM 原生运行在匹配的 harness 中，能同时拿到更高通过率和更低推理成本。

---
title: Fast Weight External Memory
title_zh: 快速权重外部记忆
authors:
- Samuel Yuan
- Hongning Wang
- Kaku Benti
affiliations:
- MIT
arxiv_id: '2612.27029'
url: https://arxiv.org/abs/2612.27029
pdf_url: https://arxiv.org/pdf/2612.27029
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 长期记忆 · 快速权重外部记忆
tags:
- fast weights
- external memory
- long context
- neural memory
- LLM
- continual learning
one_liner: 固定窗口 LLM 通过自身前向写快速权重外部记忆，无需梯度即可跨 1M token 回忆被驱逐内容
practical_value: '- Agent 长期记忆：可为每个用户维护独立、可热插拔的 FWEM 权重，共享同一 backbone；适合电商客服/导购 Agent
  保存超长会话或用户历史，不增长 KV cache，利于本地化与隐私隔离。

  - 固定内存架构：固定 8K 窗口 + 外部 MLP 写入被驱逐内容，峰值显存恒定；相比 YaRN 全上下文，在 1M token 时显存低约 3.5×、预填充快约
  2.8×，对需要长时间在线服务的推荐/搜索 Agent 有直接工程价值。

  - 门控读取策略：用线性 gate 根据 hidden state 决定是否读取记忆，且读取行为与 LM 的 next-token entropy 高度相关；在
  RAG/工具调用中可借鉴轻量 gate 或 <memory> token，按不确定性触发外部知识读取，减少无效检索。

  - 训练技巧：三阶段课程（重建→续写→QA 蒸馏）逐步唤醒记忆读写；Stage 3 只 LoRA attention/recurrence 投影、冻结 MLP，防止模型把知识死记进主干；gate
  用 lookahead loss reduction 标签训练，避免早期噪声记忆导致 gate 关闭。这些可复用到端到端 Agent 记忆训练。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

语言模型在训练中记住大量世界知识，但权重静态，不能形成新记忆；上下文窗口有限，而 test-time training/梯度更新贵且易遗忘。FWEM 给预训练 LLM 外挂一个固定大小的 fast weight MLP，由模型自己前向写读，推理时无梯度，目标是在恒定显存下跨百万 token 回忆被驱逐内容。

方法关键点：
- 外部记忆：residual MLP，d=2560, n=4d=10240；其权重 W_M1/W_M2 即 fast weights。
- 写入：把 4K chunk 和所有神经元权重嵌入拼接输入 LLM，用 FWP head（2 层 Transformer + SwiGLU + MLP）从最后 hidden state 生成 ΔW，残差更新 memory。
- 读取：线性门 σ(W_G h_t) 决定是否走 memory head；读取时 query 过 memory MLP 得到 memory token，作为下个输入，最多 64 连续/128 总读。
- 训练：三阶段课程（重建→续写→QA 蒸馏）；Stage 3 用 LoRA 只调 attention/recurrence 投影，冻结 MLP；gate 用 lookahead loss reduction 标签训练。

关键结果：在 Qwen3.5-4B 上，512K BABILong QA1 达到 14.0，与 YaRN full context 持平，显存仅 12.4GB（不到一半）；1.5M LongMemEval-M 是唯一超过 no-document 的 O(1) 同 backbone 方法；1M tokens 预填充快 2.8×，decoding 延迟恒定；MMLU/GSM8K/IFEval 基本不降。局限：RULER 随机串精确检索差，单次 O(1) 存储在细粒度事实召回上弱于 O(N) 压缩。

最值得记住的一句话：把长期记忆写成外部 MLP 的权重，由 LLM 自己前向生成更新并门控读取，是低成本、可解释的 LLM 长期记忆新接口。

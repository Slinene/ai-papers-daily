---
title: 'Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention'
title_zh: 检索层：稀疏注意力实现快速端到端检索
authors:
- Rohun Agrawal
- Hongfei Zhang
- Venkata Anoop Suhas Kumar Morisetty
- Kuan Heng Lin
- Mihir Agarwal
- Aleksander Holynski
- Davis Wertheimer
- Naigang Wang
- Pavel Izmailov
- Micah Goldblum
affiliations:
- Columbia University
- IBM
- New York University
arxiv_id: '2612.44477'
url: https://arxiv.org/abs/2612.44477
pdf_url: https://arxiv.org/pdf/2612.44477
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: RAG · 稀疏注意力端到端检索
tags:
- RAG
- Sparse Attention
- Latent Retrieval
- Multi-hop QA
- TTFT
- End-to-end Training
one_liner: 可学习的稀疏交叉注意力层在潜在空间进行外部文本检索，替代 RAG 预填充，大幅降低 TTFT
practical_value: '- 在线推荐/Agent 服务常需查询用户历史、商品知识库等外部信息，传统 RAG 预填充导致高延迟和长上下文 KV cache
  负担。Retrieval Layers 在潜在空间做检索，避免显式文本预填充，可大幅降低首 token 时延（TTFT），适合对实时性要求高的场景。

  - 传统 RAG 检索模块是固定后处理环节，无法与生成联合优化。Retrieval Layers 作为可训练层插入 LLM，只需少量 SFT 和 RL 数据即可微调，业务中可将现有
  RAG 流程替换为该层，实现端到端检索与生成联合调优。

  - 论文展示可扩展到 32M tokens 的 needle-in-haystack 检索，对电商场景中的用户终身行为序列建模、超长会话历史 recall 有借鉴意义，可尝试用该机制替代全量
  long context 或截断策略。

  - 工程实现上，Retrieval Layer 可插入现有模型（如 Qwen3-4B）作为额外交叉注意力层，后训练成本低，适合在已有业务模型上增量实验。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：RAG 是为主流的外部知识接入方式，但存在两个核心问题：检索组件是脆弱的后处理脚手架，无法端到端训练；同时将检索文本拼入上下文进行预填充，导致计算开销大、生成延迟高。

**方法关键点**：提出 Retrieval Layers，一种端到端可学习的稀疏交叉注意力层，直接在潜在空间对外部文本进行快速查找，而不是把检索到的文本预填充进模型上下文。该层可插入现有 LLM，仅需少量后训练成本。在 Qwen3-4B 中插入 Retrieval Layer，并使用自定义 SFT 和 RL 数据微调，得到 ReLay-LM。

**关键结果**：在多跳 QA 基准上，ReLay-LM 准确率超过 vanilla 模型和 post-trained RAG，同时将每查询首 token 时延降低 3 倍以上；在长对话回忆任务上表现优异；并能将 needle-in-haystack 检索扩展到 32M tokens。

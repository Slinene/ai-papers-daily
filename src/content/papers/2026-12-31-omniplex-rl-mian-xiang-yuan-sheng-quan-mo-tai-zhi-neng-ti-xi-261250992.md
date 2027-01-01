---
title: 'OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement
  Learning'
title_zh: OmniPlex-RL：面向原生全模态智能体强化学习的上下文压缩方法
authors:
- Haoran Luo
- Shangyang Wu
- Ziyue Zhu
- Qika Lin
- Jiapu Wang
- Siqiang Luo
- Luu Anh Tuan
affiliations:
- Nanyang Technological University, Singapore
- Beijing University of Posts and Telecommunications
- National University of Singapore
- Nanjing University of Science and Technology
- VinUniversity
arxiv_id: '2612.50992'
url: https://arxiv.org/abs/2612.50992
pdf_url: https://arxiv.org/pdf/2612.50992
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 全模态 Agent 的上下文压缩与 RL 训练
tags:
- Agentic RL
- Context Compaction
- Omni-modal
- Hypergraph Memory
- Reinforcement Learning
- Multimodal Agents
one_liner: 提出 OmniPlex-RL，通过分段压缩与超图记忆训练原生全模态智能体，12 个基准平均 F1 27.0 领先最强基线 4.5 点
practical_value: '- **分段压缩避免窗口饱和**：在电商导购、搜索式 Agent 长会话中，不等上下文窗口占满就主动将历史 observation
  压缩成可检索片段，同时保留关键视觉/页面特征，避免因窗口满而被迫丢弃有效信息或浪费剩余调用预算。

  - **超图记忆 + 原始媒体重开**：对商品图、详情页、视频等原生多模态内容，不要只存文本摘要；可借鉴其“存储 observation 索引并保存重新打开原始媒体的
  call”机制，在需要时回到原始像素/声音，减少压缩造成的信息丢失，提升回答准确性。

  - **每段独立样本 + per-modality moving batch baseline**：在线 RL 训练推荐/搜索 Agent 时，将长轨迹按工具调用切分为多个段落分别计算奖励，并把不同模态的
  baseline 分开维护，能缓解跨步骤信用分配问题，稳定训练。

  - **单 rollout RL 降低采样成本**：真实业务中在线试错代价高，该方法用单次 rollout 完成策略更新，可作为低资源在线 Agent 强化学习的工程参考。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：原生全模态 Agent 直接以像素、页面、帧和声音读取文本语料、知识库、长文档与音视频流中的证据，但现有方法仍面临三个问题：上下文窗口在调用预算用完前就饱和、上下文压缩会丢失关键证据、跨折叠步骤的信用分配困难。

**方法关键点**：提出 OmniPlex-RL，采用单 rollout 强化学习训练原生全模态 Agent。核心设计包括：① 分段压缩——在上下文窗口填满之前主动压缩历史 observation，释放空间；② 全模态超图记忆——将每次 observation 存储在超图记忆中，并保存可重新打开其原始媒体的调用，避免压缩造成的信息损失；③ 训练时把每个 segment 当作独立样本，使用 per-modality moving batch baseline 进行信用分配，稳定策略梯度。

**关键结果**：在 12 个文本、多模态和全模态基准上（其中 5 个为训练集外留出），OmniPlex-RL 全部取得第一，平均 F1 达到 27.0，比 8 个基线中最强方法高出 4.5 个 F1 点。代码与数据已公开。

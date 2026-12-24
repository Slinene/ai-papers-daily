---
title: 'EviCompose: Budget-Constrained Evidence Composition for Weak-Signal Risk Discovery
  over Long-Span, Cross-Session Histories'
title_zh: 预算约束下跨会话弱信号风险发现的证据组合方法
authors:
- Xin Chen
- Zhongliang Zhou
- Weipeng Zhang
- Jiaxian Chen
- Sheng Wang
- Jun Xu
- Donghui Wen
- Zhifan Hong
- Lu Chen
- Kecheng Huang
affiliations:
- Beijing Institute of Technology, Zhuhai
- Shenzhen University
- Guangdong Institute of Intelligence Science and Technology
- Zhuhai Data Innovation Application Laboratory
arxiv_id: '2612.38643'
url: https://arxiv.org/abs/2612.38643
pdf_url: https://arxiv.org/pdf/2612.38643
published: '2026-12-23'
collected: '2026-12-24'
category: RAG
direction: 预算约束下长历史证据组合与上下文构建
tags:
- Evidence Composition
- Budget-Constrained
- Weak-Signal Discovery
- Long-Span Histories
- Learnable Queries
- LLM Context
one_liner: EviCompose用可学习证据查询在token预算内聚合长历史弱信号，取得最高AUPRC与最少token消耗
practical_value: '- 在电商/服务平台的用户长生命周期行为中识别弱风险信号（如投诉前兆、恶意行为、流失倾向）时，可借鉴EviCompose的做法：不直接截断或摘要长历史，而是用可学习查询自动聚合同类片段，在token预算内保留高信息量证据，适合线上LLM推理的成本与延迟约束。

  - 将上下文构建拆成两个耦合决策——“保留哪些证据锚点”和“每个锚点周围保留多少局部上下文”，可以作为LLM输入构造的通用框架。推荐系统中为LLM打分或Agent推理筛选用户序列时，可联合优化锚点选择与上下文长度，避免固定窗口截断导致的信息损失。

  - 在证据极其稀疏（如0.27%正样本）的场景，基于信息量感知的隐式证据聚合比相似度检索或均匀采样更有效。可将该思路用于用户行为序列的压缩表示，替代简单的最近行为窗口或摘要，提升LLM对远距离弱信号的捕获能力。

  - 若业务需在有限预算内调用LLM分析长会话历史，可复用EviCompose的latent evidence components中间表示，先聚合为隐式证据再输入下游模型，能显著降低token使用，同时保持甚至提升AUPRC。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：公共服务平台积累的长跨度、跨会话历史（LCH）数据量巨大，但风险证据极稀疏——真实数据中仅0.27%的745,488个片段被确认为风险证据，且用户可能数月后才再次出现。弱信号风险往往隐式：单次会话看似正常，只有跨远距离会话结合局部上下文才能暴露。同时，公共机构不能扩大模型规模，必须严格受限于token预算，这让“保留更多证据”与“留足上下文解读”形成竞争。

**方法关键点**：将LCH上下文构建形式化为预算约束下的证据组合问题，包含两个耦合决策：选择哪些片段作为证据锚点，以及每个锚点周围保留多少局部上下文。提出EviCompose框架，采用可学习证据查询与历史片段交互，将LCH中相关片段聚合为隐式证据组件；随后依据信息量做锚点选择与上下文范围分配，在固定token预算内最大化证据信息量。

**结果**：在23,697个请求者的真实数据集上，与SOTA选择与压缩方法相比，EviCompose取得最高AUPRC且token使用量最少，验证了在严格预算下有效发现弱信号风险的能力。

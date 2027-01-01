---
title: 'SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents'
title_zh: SuperMem：LLM Agent 的全模态原生超图记忆
authors:
- Haoran Luo
- Yifan Zhu
- Mohan Zhu
- Kaiwen Xue
- Fangyu Hao
- Yu Feng
- Luu Anh Tuan
affiliations:
- Nanyang Technological University
- VinUniversity
- Beijing University of Posts and Telecommunications
- China Mobile Research Institute
arxiv_id: '2612.51000'
url: https://arxiv.org/abs/2612.51000
pdf_url: https://arxiv.org/pdf/2612.51000
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: LLM Agent 全模态长期记忆
tags:
- Agent Memory
- Multimodal
- Hypergraph
- Cross-modal Retrieval
- LLM Agents
one_liner: 用两级超边绑定原生多媒体与文本，联合跨模态召回与保守合并，在9基准上平均超最强基线9.5分
practical_value: '- 商品/内容多模态信息（标题、图片、视频、音频、属性）可组织为一个 unit hyperedge，召回时整单元返回给 LLM，保留原生媒体证据，避免只给文字摘要丢失关键信息；电商
  Agent 客服、导购、商品问答可直接套用。

  - 跨模态打分时按每个模态各自的 per-query median 做校准，只给高于中位数的模态 bonus，能有效防止文本相似度淹没有用的图片/音频证据；多模态搜索/推荐中可把这一
  trick 用于 query-item 匹配。

  - 保守合并去重（确定性规则，不调用 LLM，不删除）能抑制重复写入导致的记忆库膨胀和召回位置被挤掉；对用户行为流水、商品信息频繁更新的场景，可保护高频但重要的历史证据。

  - 充分性门控：当检索最高分低于阈值时返回空，避免无关上下文误导 LLM；电商 Agent 回答不上来时宁可不说，而不是编造或错误推荐。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

**动机**：LLM Agent 长期记忆需要处理越来越全模态的输入（文本、图像、音频、视频），但现有记忆结构存在断层：超图记忆只索引文本，而原生多模态记忆又停留在扁平或成对结构。这带来三个挑战：存储中的模态坍缩、召回时的模态差距、更新中的重复与修订。SuperMem 填补了模态-结构网格的空缺单元。

**方法关键点**：
- **全模态原生超图存储**：每个 unit（文本+媒体）绑定成一个一级超边，内部包含文本节点、passage 节点和媒体节点；同一 episode 的所有 unit 再嵌套成二级超边。写入只需共享多模态 encoder，不额外调用 LLM。
- **联合跨模态召回**：文本分数由 embedding 和 BM25 插值；媒体 bonus 对每个模态单独计算 query 与节点相似度，减去该模态的 per-query 中位数，只累加正值；再叠加时间衰减、episode 摘要和 one-hop bonus，最后经充分性门控决定是否返回完整单元（文本+原始媒体）。
- **保守合并更新**：新 unit 写入时只与同 episode 的三个最近 live edge 比较：文本度量一致则合并，冲突则新边插入并标记旧边为 superseded（不删除），否则直接插入；全程无 LLM 调用，抑制重复和修订导致的膨胀。

**关键结果**：在 9 个文本/多模态/全模态基准、3 个冻结 backbone 上，SuperMem 平均分均为第一，比最强基线平均高 9.5 分（GPT-OSS 20B: 33.3 vs 28.2；Qwen3.7 Flash: 39.2 vs 26.3；Gemini 2.5 Flash Lite: 39.9 vs 30.1）。媒体检索 R@5 达 86.6，Own@1 达 78.4；8 次重复写入后 append-only 掉 26.4 R@5，SuperMem 不变且存储不增长。

**最值得记住的一句话**：先用超图把文本和原生媒体绑成不可拆单元，再按模态各自校准、跨模态融合召回，最后用确定性规则去重不删除——三步让 Agent 记忆在全模态长期检索上同时超越结构化文本和扁平多模态方案。

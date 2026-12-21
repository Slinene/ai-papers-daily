---
title: 'KNIT: Recovering the Passage That Top-k Truncation Cuts'
title_zh: KNIT：恢复被 top-k 截断切掉的证据段落
authors:
- Zongye Lyu
- Yu Liu
- Lizhen Qu
affiliations:
- Monash University
arxiv_id: '2612.30020'
url: https://arxiv.org/abs/2612.30020
pdf_url: https://arxiv.org/pdf/2612.30020
published: '2026-12-18'
collected: '2026-12-21'
category: RAG
direction: RAG 多跳检索 top-k 截断优化
tags:
- RAG
- Multi-hop QA
- Entity Graph
- Top-k Selection
- Training-free
one_liner: 训练无关的实体链接图层将 RAG top-k 从逐段打分改为集合选择，显著提升多跳证据链完成度
practical_value: '- 在搜索/推荐/广告的最终 top-k 截断中，不要只看单 item 相关性，可引入 item 间实体共现、搭配或图谱关系做集合级选择，类似
  KNIT 保留原始相关性分数并叠加链接信号，训练无关、易于上线。

  - 用两阶段「图选 2k + LLM 精选 k」代替直接单模型重排，只增加一次 LLM 调用，就能在有限 context 预算下提升证据集合完整度，适合电商导购
  Agent 的多跳问答或商品推荐理由生成。

  - 实体链接图可做成离线一次性构建、在线查表的结构，与已有 retrieval pipeline 解耦，能作为后处理插件复用到多种召回/排序策略上，固定超参跨
  pipeline 泛化，工程成本低。

  - 当业务涉及多跳推理（如复杂活动规则、搭配推荐、攻略型搜索）时，可优先补全 bridge entity 关联的短尾 item，而不是单纯做 diversity
  或 MMR，因为实证显示实体链接而非多样性是增益来源。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：RAG 将 top-k 段落传给 LLM 作答，多跳问题的证据链必须完整落在 top-k 内才可答。但逐段打分会让只通过 bridge entity 与其他段落相连的补链段落得分低、被截断，导致证据链断裂。

方法：提出 KNIT，一个训练无关的集合选择层。保留原 pipeline 的相关性分数，叠加段落间共享实体的链接信号，从预构建的 corpus 实体图读取。先由图阶段选出 2k 个链接段落，覆盖问题所需证据；再用一次 LLM 调用从中保留 k 段。

结果：在一套固定于 MuSiQue 的配置下，对 5 个已发布检索 pipeline、5 个 corpus 共 25 对评估证据链完成率（top 5 是否包含完整链），全部提升，23 对显著。三个 Wikipedia corpus 平均提升 10.6–13.7 点；即使是最强的 PropRAG（检索时也已读图）也能被 KNIT 提升。在 Wikipedia 问答上，72B reader 在 15 对中的 13 对上从 KNIT 段落中答对更多问题。MuSiQue 分析显示图阶段的增益来自实体链接而非多样性。

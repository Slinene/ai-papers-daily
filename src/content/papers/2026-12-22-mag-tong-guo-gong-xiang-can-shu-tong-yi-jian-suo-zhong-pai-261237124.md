---
title: 'MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters'
title_zh: MAG：通过共享参数统一检索、重排与搜索规划
authors:
- Dongxu Yang
- Yuyu Luo
- Youmin Chen
- Ying Zhao
- Xiaojian Liao
affiliations:
- DeepLethe
- The Hong Kong University of Science and Technology (Guangzhou)
- Shanghai Jiao Tong University
- Tsinghua University
- Beihang University
arxiv_id: '2612.37124'
url: https://arxiv.org/abs/2612.37124
pdf_url: https://arxiv.org/pdf/2612.37124
published: '2026-12-22'
collected: '2026-12-23'
category: RAG
direction: Agentic RAG · 共享参数多阶段检索
tags:
- RAG
- Multi-hop QA
- Parameter Sharing
- Early Exit
- Reranking
- Agentic Search
one_liner: 用一个4B模型分层完成检索/过滤/重排/规划，MuSiQue final recall@10达94.85%
practical_value: '- 多跳/多轮搜索中，reranker 输入要带当前 query 或结构化 state，不要只给原始 query；电商导购 Agent
  可把已识别商品/属性/约束作为 bridge 传入重排，后续跳证据召回提升明显。

  - 用同一 backbone 的不同深度做召回/过滤/精排：浅层 late interaction 召回，中层过滤 top100→20，深层只精排20条；重排耗时降26%，召回几乎不降，适合低延迟
  RAG/搜索。

  - 共享参数 + 单个 LoRA merged 部署，比分开训三个 adapter 省约7.2GB peak显存(20.9→13.7GB)，延迟从10.2→7.3s，final
  recall只低0.7点；GPU受限时优先共享参数。

  - 维护 relation chain/search state 并用于跨轮证据融合：去掉 state 后四跳问题 final recall 掉10.9点，复杂商品比较/参数确认等需要链式证据的场景可复用。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
多跳 RAG 中，reranker 若只看到原始问题，会丢失 agent 刚建立的 bridge entity，导致后续跳证据被错误降权。论文系统检验是否可以让检索、重排、规划共享同一套权重，只通过输入和计算深度来区分阶段。

**方法关键点**
- 信息：reranker 应接收当前 query 或结构化 relation chain，而非仅原始 question。MuSiQue 固定候选集上，12层 judge 给 question+query 的 recall@10 为54.0，高于32层 question-only 的50.0；mask 掉 bridge entity 掉到43.5。
- 计算：浅层过滤 + 深层精排。对 top100 用 layer 12 打分，保留 top20 再走 layer 32，重排耗时降26%，召回接近全深度。
- 模型：MAG 基于 Qwen3.5-4B，layer4 做 late interaction 检索并融合 BM25，layer12 做过滤，layer32 做精排和 agent 规划。只训一个 rank-64 LoRA（84.9M，1.8%参数）并 merge。
- 跨轮：维护 relation chain St 记录已确认事实与来源，用于过滤、重排、repair、selection。

**关键结果**
在 MuSiQue 1,000 测试问题上，MAG 平均 final recall@10 为94.85%，与 Agentic SAG2 的95.39在 recall@10 处于等价区间（1.3点 margin）。用 BGE 替换检索/重排最终 recall 同样为94.7，但 agent 证据列表 recall@10 低6.5点。三个独立 adapter 相对共享 adapter final recall 高0.7点，但合并部署 peak 显存从13.7GB升到20.9GB。

**最值得记住的一句话**
多跳搜索 Agent 的各阶段不一定需要独立模型；把当前 query/state 喂给 reranker、用浅层过滤代替全深度排序，共享一个4B模型就能在单卡上接近 frontier API 流水线的检索质量。

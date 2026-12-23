---
title: 'TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval'
title_zh: 可审计 Agent 记忆检索的分层 5W 过滤
authors:
- Yu-Shu Chen
- Yu-Jung Liang
- Pengtao Xie
affiliations:
- Department of Electrical and Computer Engineering, University of California, San
  Diego
arxiv_id: '2612.36145'
url: https://arxiv.org/abs/2612.36145
pdf_url: https://arxiv.org/pdf/2612.36145
published: '2026-12-22'
collected: '2026-12-23'
category: Agent
direction: Agent 记忆检索与证据选择
tags:
- Agent Memory
- Retrieval
- 5W Tags
- Auditable
- LongMemEval
- LLM Agents
one_liner: 用分层 Who/What/When/Where/Why/Extra 标签索引记忆，让证据选择可审计并提升 QA 准确率
practical_value: '- 业务中可借鉴「原始证据保留 + 分层标签索引」的方式：不直接摘要或改写历史交互，而是保留原始交互并用 Who/What/When/Where/Why/Extra
  等结构化标签建索引，既保留完整性，又支持后续检索和审计。

  - 检索流程拆成显式的候选准入、排序、整体打包三阶段，每阶段输出可检查。工程实现上可以把召回、精排、上下文组装解耦，便于定位「漏召回」还是「排序被压」的问题，适合需要可解释性的合规场景。

  - 控制实验「vocabulary-preserving flat index reproduces candidate sets」提示：标签带来的候选集提升主要来自词汇信号；如果线上检索效果不好，可以优先检查标签词汇质量，而不是直接上复杂层次结构。

  - 诊断思路值得复用：论文发现 LoCoMo 失败多发生在 admission 之后，即候选已进但被排序或打包丢弃。业务上做 Agent 记忆或知识库问答时，应分别统计
  admission、ranking、packing 各阶段的丢失率，针对瓶颈优化。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：LLM agent 面对不断增长的交互历史，必须在有限 reader context 中检索相关证据。即使交互被保存，仍可能在候选召回、排序或上下文打包阶段被排除，导致答案失败。

**方法关键点**：TagGraph v2 保留原始交互（source interactions），并用 grounded 的分层 Who、What、When、Where、Why、Extra 标签索引。检索流程包含显式的候选准入、排序、整体打包，使证据选择可审计。

**关键结果**：在 LongMemEval-S-cleaned 的 325 个 Qwen-ingested 问题上，TagGraph 达到 84.62% QA 准确率，对比 BM25 76.62%、MiniLM dense retrieval 74.46%、hybrid 81.85%。基线检索同样的 tags+body，共享 GPT-4.1-mini reader 和 context policy，平均源正文上下文 5.8–6.0K tokens。配对区间支持相对 BM25 和 dense retrieval 的增益；与 hybrid 的 QA 差距不确定。top-12 完整证据检索在两种 ingestion 条件下均优于 hybrid。控制实验显示标签增强和 all-notes 控制支持词汇和排序信号；保词汇 flat index 能复现候选集，ancestor tag context 在某些条件下帮助排序。多数 LoCoMo 失败发生在 admission 之后，可通过历史 trace 识别阻塞恢复点。

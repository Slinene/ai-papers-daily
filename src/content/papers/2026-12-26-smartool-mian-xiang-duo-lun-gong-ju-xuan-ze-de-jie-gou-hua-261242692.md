---
title: 'SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool
  Selection'
title_zh: SMARTool：面向多轮工具选择的结构化记忆增强检索
authors:
- Guancen Li
- Kailong Wang
- Ling Shi
- Yongxin Zhao
affiliations:
- East China Normal University
- National University of Singapore
- Nanyang Technological University
arxiv_id: '2612.42692'
url: https://arxiv.org/abs/2612.42692
pdf_url: https://arxiv.org/pdf/2612.42692
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: 多轮工具选择 · 结构化上下文检索
tags:
- Tool Retrieval
- Multi-turn
- Context Retrieval
- Counterfactual Learning
- Memory
- Agent
one_liner: 针对多轮工具选择中的历史上下文选择问题，提出结构化记忆与反事实效用学习，显著提升工具召回
practical_value: '- 把多轮对话/行为历史拆成 typed records（意图、槽位、历史结果、用户画像等），每个记录可独立选择；工具/商品检索前先做一次轻量
  record selection，而不是直接压缩或全量拼接。

  - Counterfactual Utility Learning 的标注思路可复用：用冻结大模型或线上日志测每条上下文对目标召回/点击的增量，作为 selector
  训练信号；不依赖显式上下文标注，适合业务日志。

  - 在上下文长度或候选数预算受限时，用 top-k record selector 显式管理注入内容；对电商多轮 query 推荐、客服 agent、广告选词等场景有直接借鉴意义。

  - 离线评估要构造 stress set：长 session + 高相似但不可替换的候选（相似商品/工具/关键词），否则指标会掩盖 context retrieval
  缺陷。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：多轮工具调用中，当前用户请求常省略关键信息，工具检索必须依赖完整对话历史；但现有方法未针对多轮工具使用做上下文检索，且基准历史短、工具易区分，难以暴露问题。

**方法**：SMARTool 把交互历史组织成 typed、可独立选择的记录，并按检索效用排序。构造 stress setting：长历史 + 易混淆且不可替换工具。Counterfactual Utility Learning 用冻结 teacher 测量每条记录对目标工具 recall 的影响，再蒸馏给轻量 selector。检索时先选少量记录，再拼接给检索模型。

**结果**：域内 Recall@10 从 query-only 的 44.46 提升到 49.58；T1 单记录预算下 Recall@10 达 40.74，比最强 relevance scorer 平均高 20.56（BGE/E5）；且无需重训即可提升两个下游 pipeline。

---
title: 'Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure'
title_zh: Ramulus：从最初想法到闭环的持续研究多智能体系统
authors:
- Guanlin Mo
- Kangke Cheng
- Hu Ding
affiliations:
- University of Science and Technology of China
arxiv_id: '2612.41435'
url: https://arxiv.org/abs/2612.41435
pdf_url: https://arxiv.org/pdf/2612.41435
published: '2026-12-24'
collected: '2026-12-25'
category: MultiAgent
direction: 多智能体持续研究系统 · Claim Tree
tags:
- Multi-Agent
- Claim Tree
- Long-Horizon
- Research Automation
- Formal Verification
one_liner: 使用声明树维持长期研究状态，让多智能体跨会话协作，解决四十年未解的 Delaunay 三角剖分最坏拉伸因子问题
practical_value: '- 用持久化结构化声明树替换长对话上下文：电商 Agent 中让各子 Agent（意图解析、召回、定价）输出结构化 claims
  存入树/图，后续 Agent 基于 claims 继续决策，避免长会话判断力退化。

  - 问题生成与三指标评估（影响、新颖性、可行性）：可用于搜索推荐中的 query 推荐、营销实验假设筛选，LLM 先批量生成候选方向，再自动评估过滤，减少人工成本。

  - 对关键数值/结论增加自动验证步骤（如区间算术）：在价格预测、库存优化等数值敏感业务中可借鉴，保证 Agent 输出可信度。

  - 架构解耦：普通程序维护状态、Agent 无状态，各 Agent 可替换、并行、跨 session 工作；推荐系统多阶段 pipeline 可类似地将每阶段产出写成
  claims 供下游消费。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

动机：硬研究问题需长期多阶段推进，单一 LLM Agent 在长期会话中判断力下降，且会话结束导致进展丢失。
方法关键点：Ramulus 将每条研究线表示为 claims 树，由普通程序维护；Agent 读写 claims，使研究从一个 Agent/campaign 延续到下一个；还能从一段主题描述自动提出研究问题，并评估其影响、新颖性、可行性。
结果：确定平面 Delaunay 三角剖分最坏拉伸因子精确值为 1.5934986...，此前最好上下界为 1.5932 和 1.5949；给出两种证明：第一种跨两个 campaign（一个发现候选值与下界构造，另一个从 claims 证明精确值）；第二种直接作用于三角剖分，避开 2011 年以来使用的磁盘链方法；数值步骤经区间算术验证。另一项从研究问题生成的任务产出完整研究，逐查询证明 dense retrieval index 无法检索的内容。覆盖从最初想法到闭环的完整研究过程。

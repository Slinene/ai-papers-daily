---
title: 'SciHelix: Role-Aware Evidence Routing for Heterogeneous Knowledge Composition
  in Scientific Agents'
title_zh: SciHelix：科学智能体中角色感知的异质证据路由
authors:
- Chang Zong
- Yizhuang Dai
- Lei Zhang
- Jian Wan
affiliations:
- Zhejiang University of Science and Technology
- Zhejiang Key Laboratory of Biomedical Intelligent Computing Technology
- Pryos Intelligent Technology Co., Ltd.
arxiv_id: '2612.24405'
url: https://arxiv.org/abs/2612.24405
pdf_url: https://arxiv.org/pdf/2612.24405
published: '2026-12-15'
collected: '2026-12-17'
category: Agent
direction: 科学 Agent 工具路由与证据组合
tags:
- Scientific Agents
- Tool-Use Routing
- Heterogeneous Evidence
- Input-Output Matching
- LLM Agents
one_liner: 提出角色感知证据路由插件，按输入输出匹配跨域补充工具，提升科学 Agent 精度并保持低开销
practical_value: '- 在电商/广告的 tool-augmented Agent 中，把每个工具或数据源表示为 typed input/output
  roles（如 query→rewrites、user_id→embedding、product_id→inventory），用输入输出兼容性做候选资源检索，而不只靠语义相似度召回；这能跨部门术语找到补位数据源。

  - 参考论文的 paired solver trials 弱监督：离线利用历史会话构造“已有 plan 完整执行 vs 删除某资源后执行”的对比样本，训练轻量路由器判断是否需要补证据以及补哪个，不需要人工标注。

  - 路由决策只做增量添加，保留原 plan 已验证输出，避免改动导致已正确结果回退；论文保留至少 96.3% 正确率，适合线上稳定性要求高的推荐/广告 Agent。

  - Token 开销可设计为架构约束：路由优先返回“无需额外证据”，59.3% 运行不增加 token；工程落地时把是否补充资源做成低开销分类器，避免每次全量调用多工具。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：科学 Agent 常能检索到正确公式或数据集，却因术语差异或跨域工具缺失，遗漏可补齐计算输入的异构资源。现有 selector 仅考虑语义相关性，无法识别资源间的输入输出互补关系。

方法：SciHelix 作为插件，对已有 plan 中的资源做角色感知路由：为每个资源刻画其输出与当前 plan 缺失输入之间的匹配关系，将 input-output match 与语义相关度结合，学习两阶段判断——当前 plan 是否足够；若不足，应额外调用哪个跨源、跨域、跨类型资源。训练信号来自 paired solver trials，即同一任务下添加/不添加候选资源的结果对比。

结果：在 Qwen3.5-9B Agent 的 21,840 次配对运行中，五个 benchmark 精度提升 0.88–3.63 pp；511 次成功纠正里 391 次涉及异质证据；每个 benchmark 上初始正确答案保留率≥96.3%；59.3% 运行无额外 token，尽管总 token 增加 46.4%。代码已开源。

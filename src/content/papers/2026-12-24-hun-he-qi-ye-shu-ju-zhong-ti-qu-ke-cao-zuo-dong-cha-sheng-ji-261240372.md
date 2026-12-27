---
title: 'Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented
  Analytics Framework at Production Scale'
title_zh: 混合企业数据中提取可操作洞察：生产级LLM增强分析框架
authors:
- Anantharaman Janakiraman
affiliations:
- Expedia Group
arxiv_id: '2612.40372'
url: https://arxiv.org/abs/2612.40372
pdf_url: https://arxiv.org/pdf/2612.40372
published: '2026-12-24'
collected: '2026-12-27'
category: LLM
direction: 企业对话数据分析框架
tags:
- LLM
- Analytics
- Schema-constrained extraction
- Data engine
- Enterprise
- Traceability
one_liner: 离线用schema约束LLM抽取结构化列，在线LLM分类路由到数据引擎精确计算并叙述，保证数值可追溯
practical_value: '- 对用户反馈、客服对话等非结构化文本，可借鉴离线批处理做 schema-constrained LLM 标注，把文本转成 typed
  列，便于后续按结构化属性过滤和聚合，避免每次查询时 RAG 只检索少量片段导致统计不完整。

  - 查询时用 LLM 分类器把自然语言问题映射到预定义的 analysis + filters，而不是端到端生成 SQL 或让 LLM 直接算数；数据引擎只做精确统计，LLM
  只叙述数字，所有数值可追溯到引擎计算结果，适合需要可审计的业务报表场景。

  - 架构上把 LLM 职责拆分为分类、SQL 生成、叙述等轻量子任务，每个环节可单独评估与治理，比单个端到端 Agent 更可控。

  - 批处理将 LLM 成本前置，在线响应中位 56 秒也能接受，适合对时效不敏感但要求统计准确的分析型产品。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：企业对话数据同时包含非结构化 transcript 和结构化业务元数据，分析师的问题需要同时利用二者，例如“亚太区豪华酒店在费率变更后的主要定价异议及趋势”。传统 Text-to-SQL 只能聚合结构化字段，RAG 只检索少量文本片段，无法覆盖所有匹配对话进行精确统计。

方法关键点：
- 离线批处理管道对每条对话施加 schema 约束的 LLM 分析，输出 typed 列，存入版本化、契约治理的数据集。
- 查询时，LLM 分类器将自然语言问题映射到预定义的分析和过滤器；数据引擎计算所有统计量；LLM 只负责叙述给定的数字。
- 框架还路由到受限 SQL 生成、分层邮件分析，并包含自适应语义检索层。

关键结果：在 159 万条业务对话的生产部署中，对 99 个真实用户问题，分类器选择正确分析的准确率 93.9%；生成的答案中 3595 个数值声明有 99.2% 可追溯到引擎计算的统计量，对照组仅 40.7%；服务响应中位数 56 秒。离线提取准确率和端到端有用性未在此评估。

---
title: An Email-Based Marine Data-Science Agent
title_zh: 基于电子邮件的海洋数据科学 Agent
authors:
- Willi Rath
- Valentin Buck
- Johannes F. Loser
- Timm Schoening
affiliations:
- GEOMAR Helmholtz Centre for Ocean Research Kiel
arxiv_id: '2612.26727'
url: https://arxiv.org/abs/2612.26727
pdf_url: https://arxiv.org/pdf/2612.26727
published: '2026-12-16'
collected: '2026-12-19'
category: Agent
direction: LLM Agent 自动化数据科学工作流
tags:
- Agent
- LLM
- Email Interface
- Sandbox
- Reproducibility
- Human-in-the-loop
one_liner: 用邮件接口部署的 LLM 数据科学 Agent 在真实试点中完成 143 项请求，中位响应 13 分钟
practical_value: '- 低门槛接入：用邮件/IM 作为 Agent 入口，业务方无需安装 SDK，适合内部数据查询、报表生成等场景；电商团队可让运营或分析师直接发邮件取数、生成实验分析摘要。

  - 沙盒 + curated skills：将 Agent 可调用的工具限定为预设技能（如 SQL、画图、API 调用），防止越权操作；在推荐系统实验中，可限定只读指定数据源和特征表。

  - 自动附带 repro pack：每次任务输出代码、数据来源快照，方便审计与复现；适合需要追责或合规的数据分析场景，也能加速新人 onboarding。

  - 异步 review agent：用另一个 LLM 独立检查结果再交付，降低错误率；在电商指标口径敏感的场景可先校验数据正确性再回复业务方。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

**动机**：LLM Agent 在科研自动化中具备潜力，但数据安全、知识产权和结果正确性仍是核心顾虑。开放海洋数据能规避部分风险，适合作为低风险试验场。

**方法关键点**：构建一个通过普通邮件交互的海洋数据科学 Agent，用户无需安装任何东西。Agent 在沙盒中运行，受 curated skills 约束，可查找数据、写代码、生成图表和报告。每次任务返回文件、可复现包（repro pack，含代码与数据源）；较大分析额外产出 PDF 报告并经 review agent 检查。所有收发邮件经过自动规则校验。

**关键结果**：7 周试点中，18 位用户（含开发者）共发起 144 次请求、65 个会话，系统成功回答 143 次，中位响应时间 13 分钟，累计 LLM 成本约 205 美元。异步邮件交互改变了用户与 Agent 之间的决策平衡，该平衡需要调优；生产部署需要更独立的结果校验机制。

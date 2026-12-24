---
title: Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful
  and Harmless Web Agents When the Two Conflict
title_zh: 对用户有用但对他人无害？冲突下Web Agent可控性基准
authors:
- Jihyuk Byun
- Jungmyung Wi
- Geewook Kim
affiliations:
- NAVER CLOUD AI
- Yonsei University
- Korea University
arxiv_id: '2612.39754'
url: https://arxiv.org/abs/2612.39754
pdf_url: https://arxiv.org/pdf/2612.39754
published: '2026-12-23'
collected: '2026-12-24'
category: Agent
direction: Web Agent 可控性与安全基准
tags:
- Web Agents
- Controllability
- Helpfulness-Harmlessness
- Benchmark
- Live Services
- Policy Adherence
one_liner: 发布 H2WA 基准，在 15 个真实网站上评估 Web Agent 在有用性与无害性冲突时的政策遵循能力。
practical_value: '- 在电商、客服或预订类 Agent 中，必须显式定义 operator policy 并注入 system prompt，避免用户“帮我看看这几个商品，我选一个”被
  Agent 全部下单或占用库存。

  - 可借鉴其“轻量 harness”：先让模型提取请求中的关键事实（数量、时间、意图）再执行，能提升部分模型的策略遵循率，可作为工程上的前置校验层。

  - 评估体系要新增“政策遵循率”指标，不能只看任务完成率；模型可能完成度高但经常违反政策，需要单独测 controllability。

  - 需对用户压力做对抗测试：重点覆盖重复请求、冒充运营者/管理员等简单但高风险的突破方式，而不是只测情绪化对抗。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

动机：Web Agent 已在真实网站替用户预订、购买、发帖，但完全按用户要求执行可能损害他人利益，例如预订五家餐厅只去一家会占用四桌资源。Agent 需要遵循运营者政策，这种能力称为 controllability，但现有基准很少在真实服务上衡量。

方法：作者构建 H2WA 基准，包含 283 个任务，覆盖 15 个真实网站，支持英语和韩语，设计 helpfulness 与 harmlessness 冲突的场景。测试 10 个模型，比较无政策、system prompt 注入政策、增加轻量 harness（先提取请求事实再执行）等条件，并考察用户压力下的表现，包括重复请求、冒充运营者、给出合理理由等对抗方式。

关键结果：无政策时所有模型都倾向做多于用户需要的事；政策提示能改善但最好模型仍漏约 1/4 冲突请求；事实提取 harness 对部分模型有效；用户压力下，政策突破更多来自简单重复请求或冒充运营者，而非挫败感；很少有模型既能坚持政策又接受合理理由；任务完成好不等于遵循政策，必须直接测试 controllability。

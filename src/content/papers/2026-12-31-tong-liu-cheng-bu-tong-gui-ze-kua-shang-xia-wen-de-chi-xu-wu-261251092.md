---
title: 'Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across
  Contexts'
title_zh: 同流程不同规则：跨上下文的持续错误驱动自适应
authors:
- Haozheng Du
- Emily Lu
- Hangfeng He
affiliations:
- Enmesh AI
- University of Rochester
arxiv_id: '2612.51092'
url: https://arxiv.org/abs/2612.51092
pdf_url: https://arxiv.org/pdf/2612.51092
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 错误修复与跨上下文策略适应
tags:
- Agent
- Continual Learning
- Knowledge Graph
- Error Repair
- Policy Compliance
- LLM Agents
one_liner: 提出训练无关的 Scoped Error Repair Graph，用双知识图谱记录带上下文的修复经验，在跨组织流程中提升策略遵循与持续学习
practical_value: '- 多店铺/多品牌/多客户共享同一套运营流程（订单、退款、发票、广告投放）时，可借鉴 SERG 的双图设计：Workflow KG
  保存稳定步骤与策略规则，Error-Fix KG 保存每次失败的修复，并为每条修复记录生效的 context（店铺、品牌、区域）。复用前先判断当前 context
  是否匹配，避免跨租户规则误用。

  - 不更新模型权重、只更新外部知识图谱，适合多租户 SaaS 或平台型 Agent：不同商家的策略独立存储，便于审计、回滚、按租户隔离；新修复可以即时生效，无需重新训练或部署多套
  LoRA。

  - 阶段守卫（mechanical checks + LLM judge）实用：在执行关键动作前先做可机械校验的字段/格式检查，再用 LLM 判断证据是否支持推进，能显著减少静默策略违例；可集成到广告投放/推荐运营
  Agent 的执行管线。

  - 构造 synthetic organizations 基准的方法可复用：为多店铺/多广告主场景声明每条规则的 scope，再生成文档和标签，能评估 Agent
  的跨租户策略泛化，而非只测单策略正确率。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

**动机**

大型语言模型 Agent 经常需要跨多个组织/客户执行相同工作流（如客服处理同类型工单、财务处理发票），但各组织的规则不同且随时间变化，很多规则是隐性的，只在被违反时才暴露。一个修复在一个组织有效，在另一个组织可能违规。现有经验累积 Agent 虽然能通过外部记忆提升表现，但通常没有显式记录修复的生效范围。于是论文提出 scoped procedural learning：Agent 必须从失败中同时学到“怎么修”和“在哪些上下文里可以这么修”。

**方法关键点**

- SERG 是一个训练无关的修正层，包含两个互补知识图谱：Workflow KG 表示可执行步骤、转换和策略规则；Error-Fix KG 记录类型化失败、验证过的修复及其上下文。
- 每个修复都保留其被验证时所在的 context。复用前由 LLM judge 判断当前证据是否支持同一诊断与修复动作。
- Stage guard 结合机械检查（metadata、环境反馈）和证据引导的 LLM 判断，检查中间产出，可拒绝推进、触发有界重新生成、回溯或重规划。
- 两个 updater：error-fix updater 在 warm-up 阶段验证并存储修复；offline abstractor 按错误类型把多次修复蒸馏为 repair abstraction；workflow updater 推广成功步骤和转换。
- 模型权重固定，所有适应都发生在外部 KG 和后续执行的 guidance 中。

**关键实验结果**

- 构建了两个合成企业基准 ORGWORLD-LEDGER（10 家公司、500 任务实例）和 ORGWORLD-ADOPS（20 个广告主、18,540 个评分单元格），所有规则的 scope 对评估器已知、对 Agent 隐藏。
- 在三个 LLM backbone（Gemma 4 26B A4B、GPT-5.6 Luna、Claude Sonnet 5）上，SERG 在两个 ORGWORLD 基准上均超过 plain 和 few-shot baseline，相对更强 baseline 提升 4.2–15.0 个百分点。
- ORGWORLD-LEDGER 中 23 个本地政策覆盖标准流程的冲突实例，SERG 将合规数从 0 提升到 12（Luna）、从 2 提升到 17（Sonnet）。
- 在外部基准上，AppWorld Test-Challenge 成功率提升 12.5–23.8 个百分点，SpreadsheetBench 2 全任务通过率提升 5.0 个百分点。
- 增加 development warm-up 后，六个 ORGWORLD 分数中五个继续提升，一个持平，证明不更新权重也能持续学习。

**最值得记住的一句话**

修复经验必须连同其生效上下文一起存储，复用前先判断适用范围，才能在不重训模型的情况下实现跨租户的持续策略适应。

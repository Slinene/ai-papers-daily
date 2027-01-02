---
title: 'FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity
  Allocation'
title_zh: 基于证据的多智能体投资评审系统 FIRMAS
authors:
- Loris Bergeron
- Jérôme François
- Radu State
- Jean Hilger
affiliations:
- Banque de Luxembourg
- SnT, SEDAN, University of Luxembourg
- SnT, Finnovation Hub, University of Luxembourg
arxiv_id: '2612.50755'
url: https://arxiv.org/abs/2612.50755
pdf_url: https://arxiv.org/pdf/2612.50755
published: '2026-12-31'
collected: '2027-01-02'
category: MultiAgent
direction: 多智能体证据校验与组合构建
tags:
- Multi-Agent
- Evidence Grounding
- LLM
- Portfolio Optimization
- Backtest
one_liner: 14个LLM智能体组成证据可追溯的投资评审系统，回测净收益58%超越动量基准
practical_value: '- 多智能体分层评审+证据护栏可直接迁移到电商广告文案、搜索推荐解释的生成链路：让不同角色智能体分别生成和校验，避免幻觉表述，提高合规性和可信度。

  - 在 LLM 输出之后加一层确定性规则映射（类似把委员会定性结论转为权重）能实现可审计的推荐策略，避免直接使用 LLM 生成数值导致不稳定；可用于把 LLM
  生成的商品偏好打分散转为最终排序权重。

  - 中间过程护栏比只检查最终输出更重要：论文发现无支持声明在综合阶段放大，提示在多跳生成（例如从商品卖点生成广告文案再合成落地页）中应在每一步校验证据覆盖，而不是只做终审。

  - 成本控制思路值得借鉴：分层智能体推理总成本约 0.03 欧元/份简报，通过确定性规则替代部分生成和减少不必要 LLM 调用，可在不牺牲质量的前提下实现大规模生成推荐理由或内容。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM 智能体能规模化撰写投资评审，但报告中声明缺乏与证据的可信链接，无法审计；量化基本面策略需要可追溯的决策依据。

**方法关键点**：
- 14 个 LLM 智能体分层协作，从投资分析师到投资委员会，结合量化信号与基本面新闻分析，为股票生成评审报告。
- 每个声明必须关联检索到的证据；两道证据护栏分别检查分析师笔记和综合报告，标记无支持或矛盾的声明。
- 无支持声明占比从笔记 2.1% 升至报告 10.6%，说明综合阶段会放大问题。
- 使用确定性规则将委员会简报（favorable/neutral/unfavorable）转为投资组合权重，保证每个权重可追溯到声明和证据。

**关键结果**：
- 52 周回测 15 只欧洲大盘股，累计净收益 58.03%，毛收益 74.19%；基准动量 MOM 净收益 34.18%，毛收益 37.25%。
- 风险调整后收益超过所有基准。
- 全流程推理成本约 21.91 欧元，每份简报约 0.03 欧元。

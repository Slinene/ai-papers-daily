---
title: 'LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation'
title_zh: LifeArcBench：个人智能体长期生活事务委托基准
authors:
- Ruichao Mao
- Teng Guo
- Zhihao Liao
- Hanxiu Chen
- Zhou Fang
- Hao Wang
- Binghui Dong
- Kui Liu
- Zhubin Gu
- Xingmin Zhu
affiliations:
- Ant Group
arxiv_id: '2612.26010'
url: https://arxiv.org/abs/2612.26010
pdf_url: https://arxiv.org/pdf/2612.26010
published: '2026-12-16'
collected: '2026-12-17'
category: Eval
direction: 个人 Agent 长期任务评估
tags:
- benchmark
- personal agents
- long-horizon
- retrieval-augmented
- multi-constraint
- proactive planning
one_liner: 在中文日常服务生态中构建长期代理基准，量化跨域查询规划与多约束核算瓶颈
practical_value: '- 长期 Agent 评测采用「确定性硬约束 + LLM judge」双层评分：账户、金额、权限等硬性合规用代码校验，语义软约束交给微调
  judge；业务中可避免纯 LLM 评分漏掉硬合规错误。

  - 在 Agent 中把跨域查询规划显式化，而非让模型隐式搜索：从账单、优惠券、排班通知等异构数据源恢复未言明前提是主要瓶颈，显式 query planner
  + BM25+dense 混合检索可稳定提升 11.7–15.0 分。

  - 长程任务中不要简单地全量堆历史上下文：全量过去对话（≤60K tokens）仅把成功率拉到 56.7–75.0%，而定位并给出 1–2 条源记录可提升到 61.7–86.7%，说明先做源记录定位/摘要比扩大上下文更划算。

  - 权限边界拆成三类策略：预授权直接执行、同意后执行写操作、主动提醒时机；模型在三类上表现分化，工程上应分别设计 guardrail 与触发逻辑。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM 正从单轮助手走向陪伴用户数月的个人代理，需要从跨月账单、消息、对话中推断简短请求的未言明前提，遵守各渠道权限边界，并判断何时主动介入；现有评测缺少这类长程日常事务代理场景。

**方法关键点**：环境由交易服务账本、7 个只读连接器和家庭长期记忆构成；10 个虚构人格分布于 8 个城市，生成 600 个连续 episode、跨度 825 天，每个 persona 的可检索历史从 9.2K 增长到 166.8K tokens。评分分两层：确定性代码检查硬约束，微调 4B option-judge 评估剩余语义（300 条双标注轨迹上准确率 86.33%、κ=0.647）。

**关键结果**：12 个模型、7200 条轨迹中最佳成功率 78.00%。在 60 个未提示长程 episode 上，更强 BM25+dense 检索器为两个模型带来 11.7–15.0 分提升；将全部过去助手对话（≤60K tokens）放入上下文使成功率升至 56.7–75.0%；直接提供 1–2 条源记录将四个代表性模型从 13.3–35.0% 提升到 61.7–86.7%。主要瓶颈是主动跨域查询规划，其次是多约束核算；模型在预授权直接处理、同意后写操作和主动提醒时机上表现分化。

---
title: 'Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent
  Intelligence'
title_zh: Agensh 1.5：以多智能体智能推进成本-性能帕累托前沿
authors:
- Ting Song
- Zhihao Zhan
- Li Dong
- Shundi Wu
- Maoquan Wang
- Hanze Dong
- Xinxing Xu
- Shaohan Huang
- Rao Fu
- Shengyu Fu
affiliations:
- Microsoft Research & Code|AI
arxiv_id: '2612.26966'
url: https://arxiv.org/abs/2612.26966
pdf_url: https://arxiv.org/pdf/2612.26966
published: '2026-12-16'
collected: '2026-12-17'
category: MultiAgent
direction: 多智能体协作测试时扩展
tags:
- Multi-Agent
- Test-time Scaling
- Pareto Frontier
- Cost-Performance
- ProgramBench
one_liner: 发布 Agensh 1.5，多智能体系统在固定总 agent-hours 下推进成本-性能 Pareto 前沿
practical_value: '- 在总预算固定的情况下，用 16 个并行 agent 替代单 agent 长跑（同为 96 agent-hours），可显著提升复杂任务通过率，适合电商
  Agent 中长链路任务（如下单决策、活动策划）的并行探索。

  - 借鉴其 cost-performance Pareto frontier 评估方式：每完成 1/6 预算记录一次 test-pass rate 与 token
  消耗，用曲线而非单点指导线上 agent 编排与 early stopping。

  - 多智能体 scaling 可作为 test-time scaling 的新维度：尤其对 search/推荐里的生成式评测任务，用多个并行 worker 各跑分支，比串行增加推理步数更经济高效。

  - 工程实现上，可固定总 agent-hours 并限制每 run 时长，换取更快迭代与更好质量，业务中的成本/性能权衡可直接套用该 checkpoint 记账法。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：Agensh 1.0 已表明 agent 数量是 test-time scaling 的新维度；Agensh 1.5 进一步验证多智能体系统能推进 cost-performance Pareto frontier。

方法关键点：在五个最难的 ProgramBench 任务（FFmpeg、gromacs、pandoc、PHP-src、ctags）上，对比单 agent 与 16 agent 团队两种配置，分别使用 Claude Opus 5.5（xhigh，Claude Code harness）和 GPT 6.1 Sol（high，Codex harness）。每个 run 拥有相同 96 agent-hours：单 agent 跑 96h，16 agent 团队跑 6h；每消耗 1/6 agent-hour 记录一次 test-pass rate 和 token budget，形成 cost-performance Pareto frontier。

关键结果：在五个最难任务上，多智能体 Pareto frontier 普遍高于单 agent，且常大幅领先；跨任务平均后，除单 agent 的最初几个检查点外，frontier 上每个点均由 16 agent 团队取得。结论是：在复杂长程任务上，多智能体系统更快、更强且更经济。

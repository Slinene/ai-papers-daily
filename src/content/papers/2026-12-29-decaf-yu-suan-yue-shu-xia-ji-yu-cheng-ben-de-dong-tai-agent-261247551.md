---
title: 'DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints'
title_zh: DECAF：预算约束下基于成本的动态 Agent 规划
authors:
- Seongyun Lee
- Gangwoo Kim
- Çağatay Demiralp
- Suvodeep Majumder
- Konstantinos Kanellis
- Song Feng
affiliations:
- KAIST AI
- Amazon
arxiv_id: '2612.47551'
url: https://arxiv.org/abs/2612.47551
pdf_url: https://arxiv.org/pdf/2612.47551
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: Agent 成本感知规划与选择性修复
tags:
- Agentic Planning
- Budget Constraints
- Plan Graph
- Cost-aware
- Selective Repair
one_liner: 以统一预算协调规划图上的预留资金、路径定价与选择性修复，降低15-22%成本并提升成功率
practical_value: '- 为 Agent 工作流设置统一 token 成本预算，并将“规划开销”与“执行开销”放在同一账本；先预留当前可行路径的执行资金，再用剩余预算扩展或搜索更优路径，避免规划侵蚀执行预算。

  - 对候选工具调用或计划路径做“预测业务收益/成本”打分，选择性价比最高的路径，而不是只选成本最低或效果最好；保留廉价路径用于后续修复，适合电商购物助手或推荐
  Agent 的多步决策。

  - 选择性重规划触发：不要每次失败或误差都重新规划，设置“偏差阈值 + 硬失败”触发回滚；论文重放显示在请求修复处重规划提升12点，在继续处仅提升1点，说明重规划预算应花在高价值偏差上。

  - 离线/在线评估 Agent 时把搜索和规划产生的 token 成本计入总消耗，并按同等调优预算选基线，避免“更聪明的规划”因额外调用被掩盖。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：Agent 在规划时搜索更便宜方案本身会消耗预算，仅有 spending cap 无法指导何时停止搜索。TAPE 虽能预测动作成本并做执行期检查，但未解决“构建规划图本身该花多少预算”。
方法关键点：DECAF 在 plan graph 上统一协调三个决策：执行前预留资金，确保已有可行路径不被后续规划侵蚀；对可行路径按预测进展与成本定价并做选择，而非仅选最便宜路径；执行中当实际进展落后预测达到阈值或出现硬失败时请求修复重规划，否则继续执行。控制器只看到公开任务、观察与自身历史，所有在线调用均计费。
关键结果：在五个 benchmark 上与同等调优预算的基线相比，DECAF 成本降低15–22%，四个任务 native success 提升0.8–3.0个百分点，第五个持平；在 uncapped 对比中，相对固定宽度 TAPE 平均准确率提升4.2点，token 成本仅为其0.65倍；重放100个 AppWorld 决策显示，在 DECAF 请求修复的位置重规划使成功率提升12点，而在继续执行的位置仅提升1点。

---
title: 'To Wait or Not to Wait: When Timely Replies Matter for Interactive Agents'
title_zh: 交互式智能体何时等待用户反馈的时机审计
authors:
- Qiang Ma
- Zhiyuan Wang
- Ziyuan Qin
- Lequan Yu
affiliations:
- The University of Hong Kong
- City University of Hong Kong
- Emory University
arxiv_id: '2612.50894'
url: https://arxiv.org/abs/2612.50894
pdf_url: https://arxiv.org/pdf/2612.50894
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: LLM Agent 交互反馈等待策略审计
tags:
- LLM agents
- interactive systems
- waiting strategy
- dialogue evaluation
- ConvLab-2
- counterfactual pruning
one_liner: 提出等待 vs 提前执行边界，识别回复不变性、用户修复与评分粒度三 gate，量化等待收益
practical_value: '- 在对话式购物/客服 Agent 中，设计 wait/commit 决策前先做 reply invariance 检查：若后续用户回复大概率不改变当前行动（如已明确商品规格），可用反事实剪枝砍掉等待，降低交互延迟。

  - 评估等待收益时明确评分粒度：slot-exact 与整体任务完成可能反转结论。业务中应区分『关键槽位填充』与『最终成交/完成』，避免仅看单一指标误判等待策略。

  - 高风险操作（支付、提交订单、修改地址）可设置强制确认等待，低风险操作可提前执行并由用户后续修复；若用户修复行为频繁且代价低，可更激进地 commit early。

  - 在 Agent 上线前做 timing audit：对比 waited vs unwaited 的 between-arm gap，并观察重复回复是否被抑制，防止高延迟但无增益的等待点留在关键链路。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM Agent 多步执行时，人类监督转向高层意图与中途纠正，何时等待用户反馈成为核心决策。一直等待增加延迟，过早执行有风险但后续仍可修正，因此需要量化等待的边际价值。

**方法关键点**：提出 Wait-vs-Delay 边界，识别三个 gate：reply invariance（后续回复是否改变当前行动）、user repair（用户是否主动修复错误）、scoring granularity（评分粒度决定价值排序与增益放大）。在 GuessWhat?! 停止游戏、三个对话语料五个 LLM、ConvLab-2 闭环仿真中审计；引入 exact counterfactual pruning 在 reply invariance 下剪枝无效等待；比较集中等待与可部署 selector；在 ConvLab-2 中抑制重复回复。

**关键结果数字**：反事实剪枝对 Qwen3-4B 减少 51.4% 等待、GRU 减少 41.9%，且零决策变化。CrossWOZ 上，slot-exact 评分下集中等待比可部署 selectors 高 11.6–15.7 分，但无 slot 时反转为 13.8–17.8 分损失。ConvLab-2 中，抑制重复使 Qwen3-4B 第二次等待的完成增益从 −1.3 升至 19.3 分，槽填充增益仅 3.2 分；集中等待无显著增益，但打开 32–37 分 waited-vs-unwaited 差距。结论：timing audit 需检查 reply invariance、scoring granularity、user repair 与 between-arm gaps。

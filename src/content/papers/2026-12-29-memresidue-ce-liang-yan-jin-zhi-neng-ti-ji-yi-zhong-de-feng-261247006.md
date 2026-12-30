---
title: 'MemResidue: Measuring Risk Propagation in Evolving Agent Memory'
title_zh: MemResidue：测量演进智能体记忆中的风险传播
authors:
- Jingxian Shuai
- Xiaobin Tan
- Qirui Chen
- Xufei Su
- Quanxu Zhou
- Dianmo Sheng
- Shuangwu Chen
affiliations:
- University of Science and Technology of China
- School of Information Science and Technology, University of Science and Technology
  of China
- Institute of Advanced Technology, University of Science and Technology of China
- KlingAI Research
arxiv_id: '2612.47006'
url: https://arxiv.org/abs/2612.47006
pdf_url: https://arxiv.org/pdf/2612.47006
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Agent 记忆风险传播测量
tags:
- Agent Memory
- Risk Propagation
- Memory Residue
- LLM Agents
- Safety Evaluation
- Persistent Memory
one_liner: 提出 MemResidue 测试，量化跨任务持久记忆中原风险残留与传播，发现保留载体使 Gen2 残留显著升高。
practical_value: '- 在电商/客服等长期记忆 Agent 中，单轮输出安全不等于记忆安全；可借鉴“隐藏风险源 + 保留/移除记忆载体”的对照设计，把跨轮风险残留作为上线前的回归指标。

  - 对 Mem0、A-MEM 等外部记忆方案，不要只测当前回答，要加跨任务检索测试；本文发现这些系统同样存在传播正对比，应纳入安全评估。

  - SafePrompt 与记忆筛查是低成本防御：在记忆写入或检索 prompt 中加安全约束，可降低 Gen2 残留；适合推荐/广告文案生成场景中的内容风控。

  - 区分书面状态与行为指标，避免只看最终动作；工程上可对记忆库做来源追溯与风险载体剂量监控。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：持久记忆让经验跨任务复用，但也成为风险传播通道；当前安全输出可能与保留风险来源的记忆共存，单轮安全评估会漏掉这类残留。

**方法关键点**：提出 MemResidue 测试，用 Answer 与 Execution 两条任务链，首任务引入风险源后隐藏，后续配对保留/移除生成的记忆载体，再检索并比较 Gen2 风险残留。结合人工重建、血统控制和载体剂量测试验证测量效度，并接入 A-MEM、A-MemGuard、Mem0 等系统。

**关键结果**：18 个模型、191 个案例中，Formation 平均风险残留 Answer 65.1%、Execution 32.6%；保留载体使 Gen2 残留分别提升 12.2 和 5.8 个百分点。Execution 异质性更强。SafePrompt 降低 Gen2 残留，记忆筛查改变后续暴露。结构化/防御/内容更新记忆系统均观测到正向传播对比。

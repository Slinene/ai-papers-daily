---
title: 'ProtoGuard: Safe and Token-Efficient LLM Agent Interaction Through Formal
  Protocols'
title_zh: ProtoGuard：基于形式协议的安全高效 LLM 智能体交互框架
authors:
- Tzu-Chun Chen
- Sibtain Hamayun
- Ping Hou
- Yang Li
- Trang Thi Nguyen
- Nobuko Yoshida
affiliations:
- Microsoft Frontier Co.
- University of Oxford
arxiv_id: '2612.48936'
url: https://arxiv.org/abs/2612.48936
pdf_url: https://arxiv.org/pdf/2612.48936
published: '2026-12-30'
collected: '2026-12-31'
category: MultiAgent
direction: 多智能体形式化协议治理
tags:
- MPST
- Multi-Agent
- Protocol Governance
- Runtime Enforcement
- Token Efficiency
- LLM Coordination
one_liner: 用 MPST 形式协议静态验证与运行时治理，将多 LLM Agent 协作目标完成率从 4.1% 提升至 98.9%，token 成本降 91.5%
practical_value: '- **协议先行，角色契约生成 prompt**：对于电商/广告中的多 Agent 工作流（如选品、出价、文案生成协作），可先定义交互协议并形式化验证，再自动生成每个
  Agent 的角色契约 prompt，大幅减少交互错误和过早决策。

  - **运行时门控与协议感知调度**：在 Agent 消息传递前增加确定性门控（pre-delivery gating），只放行符合协议的消息，可避免死锁和无效传播；调度器按协议状态安排
  Agent 执行，能显著降低 token 消耗和延迟。

  - **静态验证与运行时解耦**：协议验证独立于任务决策，不限制业务模型的自由发挥，适合在现有多智能体推荐/广告系统中作为安全执行层引入，无需修改核心算法。

  - **可复用的工程结论**：形式化协议可作为随机 LLM Agent 的“执行层”，提升可靠性的同时大幅节省成本，对高并发、低延迟的在线推荐场景有直接参考价值。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：LLM Agent 团队常由 workflow graph 协调，但结构/类型检查无法保证交互安全——可能出现死锁、决策未传播、过早行动等问题；即使计划合理，运行时偏差仍难以避免。

**方法关键点**：ProtoGuard 基于 multiparty session types (MPST)，提供通信安全与进度的形式化保证。流程为：用 LLM 起草全局协议草案 → 通过 MPST 检查并自动精炼至形式有效 → 派生每个角色的专属契约。运行时通过四层治理执行：① agent prompt 中嵌入角色契约；② 确定性监控捕获违规；③ 消息传递前门控（pre-delivery gating）阻止非法交互；④ 协议感知调度器按状态推进。该框架强制交互保持在已验证协议内，但不约束任务层决策。

**关键结果**：在多个多智能体基准和 LLM 上评估，宏观平均目标完成率（GCR）从 skills-only 基线的 4.1% 提升至完整配置的 98.9%；运行时强制消除了所有已传递的协议违规；平均执行时间从 249.6s 降至 47.6s；每次试验的运行时 token 成本降低 91.5%。对比三个外部 workflow 基线，最高 GCR 仅 22.6%。验证并强制执行的协议显著提升了多 LLM 协作的正确性、安全性和效率。

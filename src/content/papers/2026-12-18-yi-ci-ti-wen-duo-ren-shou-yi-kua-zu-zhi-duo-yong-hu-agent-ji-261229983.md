---
title: 'Ask Once, Answer Many: Rethinking Shared Memory for Multi-User Agents Across
  Organizational Silos'
title_zh: 一次提问，多人受益：跨组织多用户 Agent 共享记忆再思考
authors:
- Xuhang Shi
- Linyao Zheng
- Zhifang Mao
affiliations:
- Beijing University of Posts and Telecommunications
- Xi'an Jiaotong University
arxiv_id: '2612.29983'
url: https://arxiv.org/abs/2612.29983
pdf_url: https://arxiv.org/pdf/2612.29983
published: '2026-12-18'
collected: '2026-12-21'
category: MultiAgent
direction: 多用户 Agent 共享查询与最小披露路由
tags:
- Shared Memory
- Multi-Agent
- LLM Planner
- Privacy
- Relational Router
- Query Planning
one_liner: 提出 VJI 用联合 LLM 查询与确定性关系路由，在隐私最小披露下提升多用户 Agent 准确率
practical_value: '- 在客服/商家智能助手等多用户场景，将多个 pending 任务的数据获取合并为一个共享查询，通过 Shared Receipt
  Memory 池化原始结果，可降低对数据源/同事的打扰频次与 token 成本。

  - 隐私敏感业务（多租户、多品牌）可借鉴 fail-closed 确定性关系路由器：L1 存原始收据，L2 只投影任务相关列/行，禁止 raw fallback，比用
  LLM 做权限过滤更可控、可审计，且零原始回复跨租户转发。

  - 工程实现上，给每个派生的 L2 附审计证书（declared-demand equivalence），为后续合规审查和对抗性审计提供证据链；这在电商平台多商家数据协作中可复用。

  - 注意边界：当每轮可用查询数增加（如每轮 3 次）或宽表多查询 schema 下，联合规划收益会缩小甚至反转；引入前需根据实际预算/延迟约束做 A/B 评估。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**
组织内 LLM 助手同时服务多个用户，需要从同事私有 silo 获取证据，但打扰预算有限。共享记忆在获取阶段就已决定：窄问单用户会丢弃同事需要的数据；宽问并转发原始回复则泄露同行记录。

**方法关键点**
VJI 采用“先宽后窄”。联合 LLM planner 每轮为多个用户生成一个共享查询，获取回复后池化到 Shared Receipt Memory (L1)。随后，确定性、fail-closed 的关系路由器根据每个任务声明的需求，从 L1 派生 Task-Scoped Working Memory (L2)，只暴露相关列/行，并附审计证书，禁止原始回复回退。

**关键结果**
在 PeopleJoin-QA 的 47 个组织、每轮 1 查询条件下，VJI 比批量个体规划准确率提升 +9.31 pp (p=0.0006)，且跨运行、payload 费用和第二模型家族复现。当每轮允许 3 个查询或预算放宽时增益缩小，并在宽表多查询 schema 下反转。在相同共享收据上，验证路由比 raw forwarding 减少 cataloged exposure 75.7%，使同表 peer-row 暴露任务几乎减半；对抗性安全准确率 cataloged +8.85 pp、open-semantic +16.81 pp，在 62,500 对模糊证书（40.01% 接受率）中零错误交付。池化更多 L1 cells 会以更高的残余 open-semantic 泄露换取准确率。

---
title: 'PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party
  Negotiations?'
title_zh: PluribusBench：AI智能体能否在多利益方谈判中称职代表用户利益
authors:
- Alan Zhu
- Joseph E. Gonzalez
affiliations:
- University of California, Berkeley
arxiv_id: '2612.29306'
url: https://arxiv.org/abs/2612.29306
pdf_url: https://arxiv.org/pdf/2612.29306
published: '2026-12-17'
collected: '2026-12-18'
category: MultiAgent
direction: 多智能体谈判与利益代表评估
tags:
- multi-agent negotiation
- LM agents
- strategic prompting
- benchmark
- self-play
one_liner: 提出多智能体谈判基准，发现策略提示可大幅利用普通agent并导致全局奖励崩溃
practical_value: '- 多智能体协商/竞价系统（如广告实时竞价、智能客服议价）不能只依赖“最大化用户利益” prompt，需加入抗策略对抗测试，模拟
  holdout、framing 变化等策略对手，观察收益变化。

  - 全局奖励崩溃提示机制设计关键：限制沟通轮次、统一消息格式或引入中介/拍卖机制，可降低策略 prompt 造成的全局福利损失。

  - LLM agent 对早期提案和 framing 有系统性偏差，可在排序或协商系统中加入程序化规则系统作为安全 fallback，防止被非 AI 对手利用。

  - Self-play prompt optimization 思路可迁移：在多智能体场景中用自对弈迭代优化 prompt 与机制参数，但需同时监控全局收益，避免个体收益提升导致整体崩坏。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：LM agent 即将被用于代表用户进行多方协商（日程、销售、外交），但现有混合动机评估侧重集体结果或方数过少，无法反映真实利益冲突与策略对抗。

**方法关键点**：PluribusBench 包含六个共识构建环境，最多 20 个具有不同偏好的 agent 实时协商达成共识；对 6 个 LM 在 3600 局中评估，考察 agent 代表用户利益的能力。

**关键结果**：仅提示“最大化奖励”的 agent 会被策略提示的 agent 利用，奖励最多高 76%；当所有 agent 都提示策略时，全局奖励崩溃最多 84%。进一步分析发现 agent 对 framing 敏感，偏好早期提案，可被非 AI 程序化 agent 利用。较新模型更稳健，但旧模型在某些设置中仍胜出。机制设计与 self-play prompt 优化可缓解部分失败。发布全部日志，含 70 万+动作与 89M tokens。

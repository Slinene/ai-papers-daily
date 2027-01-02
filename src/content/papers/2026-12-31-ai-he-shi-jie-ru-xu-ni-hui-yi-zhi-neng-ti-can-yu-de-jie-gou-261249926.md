---
title: When Should AI Join In? Structuring and Pacing AI Agent Participation in Virtual
  Meetings
title_zh: AI 何时接入：虚拟会议智能体参与的结构化与节奏控制
authors:
- Longfei Chen
- Yun Wang
- Liwenhan Xie
- Sean Rintel
- Yan Lu
- Quan Li
affiliations:
- ShanghaiTech University
- Microsoft Research Asia
- National University of Singapore
- Microsoft Research
arxiv_id: '2612.49926'
url: https://arxiv.org/abs/2612.49926
pdf_url: https://arxiv.org/pdf/2612.49926
published: '2026-12-31'
collected: '2027-01-02'
category: MultiAgent
direction: 多智能体协作 · 介入节奏控制
tags:
- AI Meeting Agents
- Plan-and-Pace
- Multi-Agent Coordination
- Proactive Intervention
- Turn-Taking
one_liner: 提出计划-节奏（plan-and-pace）行为框架，将会议智能体职责划分为四个协调目标并在 Chorus 系统中验证
practical_value: '- 将主动型 Agent 的决策拆成“propose 候选动作”与“pace 执行决定”两层，可借鉴到客服 Agent、直播数字人、营销会话
  Agent 中，避免频繁打断用户或输出不合时宜的推荐。

  - 按协调目标划分 role-specialized agents，比单个 generalist agent 更容易让用户理解职责边界；在推荐 Agent 中可以考虑按业务目标拆分多个子
  Agent（如召回、解释、追问），并通过共享工作区保持状态一致。

  - 对候选动作采用 execute / defer / merge / drop 四类决策，可作为实时交互 Agent 的通用 pacing 策略，尤其适合电商客服、实时选品、搜索推荐
  Agent 在面对流式用户行为时控制输出时机。

  - 工程上可以记录候选动作队列与时间戳，用规则或轻量模型打分决定是否立即执行、延迟合并或丢弃，避免高频打扰；这与推荐系统重排中的 filter/merge 逻辑类似，可直接复用。'
score: 7
source: arxiv-cs.HC
depth: abstract
---

动机：AI 主动参与虚拟会议时，最大问题不是能力不足，而是行动时机与职责模糊，导致打断讨论、破坏轮次协调与共享注意力。

方法：通过 N=12 的形成性研究归纳需求，提出一个行为框架：将 agent 职责围绕四个协调目标划分，并引入 plan-and-pace 循环——先持续生成候选动作，再根据会议状态决定执行、延迟、合并或丢弃。基于该框架实现 Chorus：四个角色专用 agent 与一个共享工作区协同。

结果：Study 1（N=12）表明，相比单一 generalist agent，Chorus 让参与者感知到更清晰的职责边界和行动目的；Study 2（N=9）编码分析显示，With-Pacing 条件下干预的相关性和时机适当性均优于 Without-Pacing。结果表明，通过显式职责划分和上下文敏感的 pacing，可以使主动式会议 agent 的介入更具可读性与适切性。

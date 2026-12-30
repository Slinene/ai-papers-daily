---
title: 'The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs'
title_zh: 萤火虫效应：多智能体 LLM 的时间同步涌现
authors:
- Sagi Shaier
- Orit Peleg
affiliations:
- Johannes Gutenberg University of Mainz
- University of Colorado Boulder
- Santa Fe Institute
arxiv_id: '2612.46851'
url: https://arxiv.org/abs/2612.46851
pdf_url: https://arxiv.org/pdf/2612.46851
published: '2026-12-29'
collected: '2026-12-30'
category: MultiAgent
direction: 多智能体 LLM 时序同步与安全
tags:
- LLM agents
- temporal synchronization
- multi-agent systems
- emergent behavior
- AI safety
one_liner: 首次发现并系统分析多智能体 LLM 在动作时间上的自发同步，该现象跨模型普遍存在且难以通过指令消除。
practical_value: '- 在电商促销、批量推送、库存秒杀等场景中，若多个 Agent 同时执行相同动作（下单、发券、发消息），可能造成系统尖峰或风控误判；可借鉴论文结论，在调度层引入随机延迟或显式时间解耦，而不是依赖
  prompt 约束。

  - 论文发现改变 persona 和指令对同步削弱无效，而向 Agent 暴露不同“当前时间”能可靠打破同步；在工程实现中可以通过给不同 Agent 实例设置时钟偏移、异步触发或时间噪声来避免同步。

  - 监控多智能体系统的动作时间分布，检测过早同步（如多个 agent 在同一秒内集中操作），作为风险信号或熔断阈值。

  - 虽然该研究不直接评估推荐效果，但同步效应可能影响 A/B 测试或流量实验：多个 agent 同时上线可能造成时间维度上的混淆，建议在实验设计中加入时间随机化。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：多智能体 LLM 系统在现实任务（邮件、代码、社交网络）中越来越多地决定“何时”行动，但现有研究只衡量协调“做什么”，忽略时序同步风险。同一动作在不同时间可能无害或有害，例如所有人同时访问网站、卖出股票或发帖会导致崩溃、市场下跌或账号被标记。受萤火虫自发同步启发，作者首次研究 LLM 智能体的时间同步现象。

**方法关键点**：分析智能体的内在时间偏好、同步程度、强化/弱化因素及机制；对比萤火虫渐进相位调整；测试指令、persona、不同当前时间、任务、工具、群体规模的影响；覆盖 21 个模型（Qwen3-0.6B 到 Claude Fable 5.2）。

**关键结果**：(1) 智能体有强内在时间偏好，无交互也同步，观察他人时间会加强同步；(2) 与萤火虫渐进调整不同，LLM 智能体倾向采纳彼此精确动作时间，导致同步突变；(3) 指令与 persona 几乎无效，只有暴露不同当前时间能可靠打破同步；(4) 所有测试模型、任务、工具和群体规模下均出现同步，说明该安全风险模型无关。

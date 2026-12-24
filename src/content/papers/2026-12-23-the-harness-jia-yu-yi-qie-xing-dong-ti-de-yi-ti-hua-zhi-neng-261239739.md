---
title: 'The Harness: One Agent Harness for Anything that Acts'
title_zh: The Harness：驾驭一切行动体的一体化智能体平台
authors:
- Sihan Xu
- Zilin Wang
- Hui Shen
- Zhengjie Xu
- Weiyang Jin
- Yuwei Niu
- Ye Li
- Jiechen Zhang
- Yinpei Dai
- Yunhao Luo
affiliations:
- University of Michigan
- Nanyang Technological University
- EPFL
- Princeton University
- University of Virginia
arxiv_id: '2612.39739'
url: https://arxiv.org/abs/2612.39739
pdf_url: https://arxiv.org/pdf/2612.39739
published: '2026-12-23'
collected: '2026-12-24'
category: Agent
direction: 智能体分层控制与具身策略编排
tags:
- Agent
- Hierarchical Control
- Embodied AI
- Foundation Models
- Vision-Language-Action
- OSWorld
one_liner: 以代码→学习策略→LLM的分层决策顺序统一具身智能体，显著提升成功率与实时响应
practical_value: '- 借鉴分层决策：将推荐/搜索中高频动作（召回、粗排、规则重排等）封装为 learned policy 或函数，让 LLM 只生成高层计划或处理异常分支，避免每步查询大模型，降低延迟与
  token 成本。

  - 引入有界技能与实时守卫：将已有策略模型注册为 bounded skills，用反射树做健康监控（如库存、预算、异常曝光），在毫秒级响应而不依赖 LLM。

  - 固定安全盾：在 Agent 输出动作后增加统一合规校验层（如价格、广告法、内容红线），拦截非法命令，防止 LLM 幻觉导致风险。

  - 配置化集成：设计统一配置层解耦 LLM、技能、工具与下游环境，便于 A/B 测试、替换底层模型或快速接入新渠道。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

动机：现有从像素行动的智能体主要走两条路线——训练专用动作模型，速度快但领域窄；直接调用基础模型，通用但慢、贵且每一步等待模型不安全。两者难以兼顾。

方法关键点：The Harness 是一个开放平台，将基础模型转化为任意具身环境的策略。核心是固定决策顺序：先执行代码，再调用学习策略，最后求助语言模型。模型负责编写程序来感知、行动并检查结果；程序把训练好的动作模型封装为有界技能（bounded skills）调用；智能体生成的守卫（guards）在每一步实时反应，无需查询模型；另有固定盾牌（shield）校验每条命令。模型、技能、工具、具身环境和基准均可通过配置接入。

关键结果：在 RoboDojo 全部 34 个非 Open 任务上，Max 设置取得 72.12 分（64.58% 成功率）；在 OSWorld 上取得 59.4% 成功率，比单独 GUI 策略提升 13.0 个百分点；在 Minecraft 中从空库存击败末影龙，反射树响应中位数 0.001 秒，而模型回复中位数为 2.25 秒。

---
title: 'Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents'
title_zh: 学习改进目标：自进化 Agent 的群体级缺口检测
authors:
- Florin Cuconasu
- Kwei-Herng Lai
- Mohammad Alqudah
affiliations:
- Sapienza University of Rome
- Microsoft
arxiv_id: '2612.50973'
url: https://arxiv.org/abs/2612.50973
pdf_url: https://arxiv.org/pdf/2612.50973
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 自进化 Agent 群体缺口检测
tags:
- self-evolving agents
- gap detection
- weak supervision
- group intelligence
- conversation mining
one_liner: 从群体对话和弱反馈中学习可读、可修订的缺口定义，显著提升群体级未满足需求的检测召回
practical_value: '- 在电商客服/推荐 Agent 场景中，不要只依赖单条投诉或单个会话的负反馈，可以聚合多用户多轮对话，用迭代提炼的方式挖掘群体级需求缺口（例如：某品类推荐缺失、搜索无结果、特定场景回答质量下降）。

  - 可借鉴「可读的 gap definition」：把检测标准写成自然语言规则，而不是黑盒模型，方便人工审核、修订和回滚，也便于在业务中作为审计依据。

  - 采用「更新策略」控制定义修订的频率和条件，避免因为个别噪声会话频繁改写标准；可以在线上引入类似置信度阈值或多数投票机制，只在证据足够强时更新定义。

  - 弱监督场景下，先用少量标注或规则初始化 gap definition，再结合真实生产对话持续迭代，能快速提升召回，适合冷启动或标注资源有限的电商/推荐 Agent
  场景。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：自进化 Agent 更新自身时通常假设存在明确的奖励、测试或评估器来界定改进目标，但当 Agent 服务一个群体（如聊天频道、共享工作区）时，需求缺口往往分散在多个用户和多轮对话中，没有任何单条反馈能完整揭示问题。因此需要从群体活动本身发现“什么需要改进”。

**方法**：提出学习一个可读、可修订的 gap definition，即关于什么算作 agent 可解决缺口的自然语言标准。框架包含两个核心组件：insight extractor 从对话和可用反馈中提取洞察，refiner 据此修订 gap definition；更新策略决定何时提议修订以及是否采纳该修订，避免频繁震荡。整个过程可在弱监督下运行。

**结果**：在对照合成语料（有金标缺口）和真实生产对话（仅弱监督）上评估，使用四个检测器模型，学习 gap definition 后，合成数据平均召回提升 14.8%，生产数据平均召回提升 38.2%，表明学习“什么算缺口”能大幅提升群体未满足需求的检测能力。

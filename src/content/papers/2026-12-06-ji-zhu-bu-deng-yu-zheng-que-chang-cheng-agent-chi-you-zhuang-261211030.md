---
title: 'Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not
  Check It'
title_zh: 记住不等于正确：长程 Agent 持有状态却不核对状态
authors:
- Haoyu Wang
- Zhiyu Yang
- Zhen Wang
- Hanqing Wang
- Kaichen Huang
- Shuo Wang
- Bo An
affiliations:
- Nanyang Technological University
- University of Texas at Dallas
- Nanjing University
- Shanghai University of Finance and Economics
- Tsinghua University
arxiv_id: '2612.11030'
url: https://arxiv.org/abs/2612.11030
pdf_url: https://arxiv.org/pdf/2612.11030
published: '2026-12-06'
collected: '2026-12-18'
category: Agent
direction: 长程 Agent 状态管理与评估
tags:
- Long-Horizon Agents
- State Management
- Context Compaction
- Agent Harness
- Failure Analysis
- Evaluation
one_liner: 提出 Vendor Onboarding 测试床，发现长程 Agent 失败分遗漏动作和错误状态，压缩只解决前者
practical_value: '- 电商/广告长流程 Agent（店铺入驻、广告计划创建、客服多轮）中，状态正确性不能靠“记下来”保证：harness 需要增加
  state checker，定期把 agent 持有的关键状态与原始来源（数据库、API 返回值、操作日志）做比对。

  - 不要只依赖 context compaction 来压缩长上下文：实验显示 compaction 能减少遗漏动作，但无法纠正基于错误值的行动；反而可能固化错误。建议在压缩点之前对状态做一次校验。

  - Agent 自己写的记录文件很可能成为错误来源，甚至被静默编辑后仍会跟随自己的记录。工程上可以对 agent 记忆文件加版本号、哈希或只追加日志，并设计“重读源数据”的触发机制。

  - 评估长程 Agent 时，用可控测试床代替反应式环境：固定事件流让每个动作有参考，能区分“步骤太难”和“状态错误”两类失败，便于定位模型或 harness
  的问题。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有长程 Agent 基准无法区分失败来源于单步难度还是状态错误；反应式世界无法提供平行对照。需要可控测试床专门研究状态维持正确性。

**方法**：提出 Vendor Onboarding，一个可缩放、可控制的长程测试环境。每步本身很容易，状态量由参数设定，固定事件流为每个动作提供参考基准。在四个 frontier 模型和四个 agent harness 上评估。

**关键结果**：发现两类失败模式：一类模型随上下文增长遗漏必要动作；其他模型基于错误值行动，错误值来自它们自己写的记录和程序。干预实验显示，context compaction 能消除第一类失败，但对第二类无效；即使 agent 的记录被静默编辑，它仍会跟随自己的记录。结论：harness 应检查 agent 持有的状态与来源的一致性，而不仅是保存状态。

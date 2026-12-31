---
title: Self-evolving AI agents acquire and transfer experimental know-how
title_zh: 自进化AI智能体获取并迁移实验技能
authors:
- Kailu Zhou
- Abdur-Raheem Al-Hallak
- Logan Sundaram
- Ruhi Yusuf
- Jianyao Gu
- James Hu
- Shawn Chen
- Yulong Dong
- Zheshen Zhang
affiliations:
- University of Michigan, Ann Arbor
arxiv_id: '2612.48797'
url: https://arxiv.org/abs/2612.48797
pdf_url: https://arxiv.org/pdf/2612.48797
published: '2026-12-30'
collected: '2026-12-31'
category: MultiAgent
direction: Agent 自进化与实验知识迁移
tags:
- AI agents
- self-evolution
- knowledge transfer
- shared memory
- experimental know-how
one_liner: 提出 eSPIRIT 框架，通过共享记忆积累并跨任务迁移实验 know-how，在量子光接收机和光子芯片上验证
practical_value: '- 共享记忆库设计：将 lessons（经验教训）、tool coordination（工具调用顺序）、workflows（执行流程）与数据分离存储，供不同
  Agent 检索和继承。电商场景可构建投放策略、推荐调参、实验诊断的 know-how 库，减少重复试错。

  - 跨任务迁移加速冷启动：先从简单任务或小流量场景积累记忆，再迁移到更复杂任务。论文中继承六态任务记忆的 Agent 在八态任务上学习时间减半，对应业务中可把成熟品类的推荐经验迁移到新品冷启动。

  - 少量人工示范 + 闭环自进化：仅需一次人类演示即可启动 Agent，通过“建模-实验-反馈-更新记忆”闭环持续改进。可用于广告投放 Agent、推荐策略搜索等，降低对专家干预的依赖。

  - 工作流固化与代码化：将实验操作流程（workflows）作为记忆一部分，使隐性 know-how 显性化，便于跨团队复用。在实验中可把效果好的 agent
  决策逻辑固化为可版本化、可审计的 workflow。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**  
实验 know-how（隐性判断、故障诊断、工具协调）主要依附于研究者个人，积累慢、传播差。现有 AI agent 能执行实验并跨会话保留经验，但尚未证明其自身物理实验中获得的 know-how 可转移给其他 agent。

**方法关键点**  
eSPIRIT 框架让多个协作 agent 通过“建模-实验-自我进化”闭环，将 know-how（lessons、tool coordination、workflows）与数据整合进共享记忆。Agent 可从共享记忆中继承、检索并继续细化，实现跨任务、跨平台的知识迁移。

**关键结果**  
- 量子光接收机任务：重构决策逻辑的 agent 以 1/3 硬件资源匹配最佳机器学习设计；继承六态任务记忆的 agent 在八态任务上达到相同误差的时间不到无记忆 agent 的一半；硬件实测接收机误差比最佳常规设计低 29%，首次实验性八态 QAM 接收机超越标准量子极限。
- 耦合环光子芯片任务：从一次人类演示开始，agent 引导 Kerr 光梳通过 Turing-roll 态到达孤子；记忆扩展少量次数后，第二芯片也达到孤子，无记忆 agent 一小时内未能成功。

结论：agent 能使实验 know-how 累积并可跨 agent/平台迁移，具备此前仅属于人类研究者的能力。

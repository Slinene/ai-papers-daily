---
title: 'Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision
  Strategies on AI-Esport Bench'
title_zh: 回归规则：黑盒LLM在AI电竞基准上合成自进化白盒决策策略
authors:
- Chuyu Ma
- Shangzhe Ning
- Weiyu Ma
- Zikang Li
- Xinyu Cui
- Jian Zhao
affiliations:
- Beijing Zhongguancun Academy
- Tianjin University
- University of Science and Technology of China
- Beijing University of Posts and Telecommunications
- Institute of Automation, Chinese Academy of Sciences
arxiv_id: '2612.49047'
url: https://arxiv.org/abs/2612.49047
pdf_url: https://arxiv.org/pdf/2612.49047
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 离线代码空间优化 · 白盒策略合成
tags:
- LLM
- Agent
- Decision Making
- White-box Policy
- Self-evolution
- Benchmark
one_liner: 编码智能体离线生成可审计规则策略，零API成本部署，在七款游戏竞技中排名第一
practical_value: '- **LLM 离线生成规则策略，线上零成本可审计**：在推荐/广告场景中，可以用 LLM 离线生成规则树、决策逻辑或轻量级可解释模型，冻结后部署，避免在线
  LLM 推理成本和延迟，同时保留白盒可审计性。

  - **相对竞争评估替代静态基准**：构建动态对抗评估环境（如 A/B 对战、仿真用户对战），避免离线指标饱和，更真实反映策略在动态环境下的表现。

  - **联合代码与行为日志审计**：对生成策略进行代码静态检查和运行日志回溯，可发现静默逻辑缺陷（如空推荐结果、优先级错乱）。借鉴其识别的四类失败模式：语义基础、优先级排序、跨规则耦合、证据驱动迭代，用于排查推荐规则或策略代码。

  - **共享参考策略校准对比**：在离线评估中使用固定基线 agent 作为“参照物”，消除不同实验批次间的评估偏差，提高离线评估可信度。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：深度强化学习（DRL）训练的游戏策略强但黑盒难审计修复；手写规则可解释但开发复杂。论文探索“回归规则”范式——在程序空间中用 LLM 作为离线决策优化器，生成自进化白盒规则策略。

**方法关键点**：编码智能体基于预训练先验，通过本地练习赛和日志检查，编写、测试并进化独立规则策略，最终冻结代码用于实时游戏，推理时零 LLM 调用。构建 AI-Esport Bench，包含 7 款游戏、4 种类型、124,568 场直接对抗赛，避免静态基准的分数饱和。

**关键结果数字**：GPT-6.3 Astra 在参加的 7 个游戏中均排名第一；开发阶段击败 Hokoff DRL agents；一个 353 行的王者荣耀策略在 600 场正式比赛中以零在线 API 成本执行。代码与行动日志联合审计发现静默零异常缺陷（如 80,640 次空棋盘结束）和四类失败模式：语义基础、优先级排序、跨规则耦合、证据驱动迭代。重放 16 个 Battlegrounds 策略对共享参考表 Base-H 时，64 个跨队列比较中 12 个结果被反转，包括两个队列冠军。

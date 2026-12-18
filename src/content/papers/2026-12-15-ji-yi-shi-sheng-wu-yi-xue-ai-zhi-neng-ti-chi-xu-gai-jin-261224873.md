---
title: Memory Enables Continual Improvement of Biomedical AI Agents
title_zh: 记忆使生物医学 AI 智能体持续改进
authors:
- Chen Jin
- Kexin Xu
- Hossein A. Rahmani
- Mozhgan Saeidi
- Colleen McGregor
- Chloe Hyun-Jung Lee
- David Fawkner-Corbett
- Chaeeun Lee
- Meng Zhou
- Liqun Zhao
affiliations:
- AstraZeneca
- University of Oxford
- Pathos AI
- University College London
- University of Edinburgh
arxiv_id: '2612.24873'
url: https://arxiv.org/abs/2612.24873
pdf_url: https://arxiv.org/pdf/2612.24873
published: '2026-12-15'
collected: '2026-12-18'
category: Agent
direction: Agent 外部记忆持续改进
tags:
- Agent Memory
- Continual Learning
- Biomedical AI
- External Memory
- LLM
one_liner: 通过外部记忆蒸馏可解释原则，让固定 LLM agent 无需重训练或标签即可持续提升
practical_value: '- 借鉴 DiME 的外部记忆机制：在推荐/搜索 Agent 中积累决策原则而非具体答案，适用于 query 改写、排序策略调优等反馈延迟场景；用
  LLM 对候选输出打分筛选高质量经验，无需依赖显式正确标签。

  - 设计可读可检查的记忆：存储人类可读的 analysis strategies 和 checks，便于业务专家审核和迭代，比黑盒 embedding 记忆更可控、可解释。

  - 无需 fine-tune 即可提升固定 LLM 表现：在电商场景中，对已有 LLM 驱动的推荐解释、选品理由生成，通过外部记忆持续优化，降低重训成本。

  - 跨 agent 迁移记忆：可将一个业务线学到的策略原则应用到其他业务线，加速冷启动，尤其适合多租户或多场景的推荐系统。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：科学研究需要累积经验，但现有 AI agent 每次从零开始，难以可靠积累自身能力；生物医学领域反馈缺失、噪声大、延迟高，决策需在不知对错时决定保留什么。

**方法关键点**：提出 Distilled Memory Evolution (DiME)，一种外部记忆，使固定 LLM agent 无需模型重训练或正确答案标签即可持续改进。DiME 用未见过答案的 LLM 对每次尝试打分，将充分支持的经验蒸馏成人类可读的原则，描述分析策略和检查点，而非直接答案。

**关键结果**：在 BioMysteryBench 真实数据开放生物信息学问题上，DiME 将 Claude Opus 5.5 提升至 85.6%，超过排行榜最佳 Claude Fable 5.2 的 83.7%；DeepSeek V4.1 Flash 从 67.8% 提升至 76.7%。在六个额外基准上持续提升，记忆可在 agent 间迁移。在克罗恩病任务中，学到的原则改变同一 agent 对已发表研究未见过数据的分析，盲审专家偏好 DiME 的解读；提名的大多数药物靶点在超 3000 患者独立队列中保持变化方向。可读可检查的记忆有望帮助 agent 在反馈延迟的科学领域积累方法学。

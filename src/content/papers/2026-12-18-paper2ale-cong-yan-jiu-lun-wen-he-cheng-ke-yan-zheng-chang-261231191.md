---
title: 'Paper2ALE: Synthesizing Verifiable Long-Horizon Agents'' Last Exam-Style Tasks
  from Research Papers'
title_zh: Paper2ALE：从研究论文合成可验证长程智能体任务
authors:
- Ruihua Luo
- Yuan Guo
- Jiaxuan Li
- Yilong Chen
- Jiani Wu
- Jie Xu
affiliations:
- School of Science and Engineering, The Chinese University of Hong Kong, Shenzhen
arxiv_id: '2612.31191'
url: https://arxiv.org/abs/2612.31191
pdf_url: https://arxiv.org/pdf/2612.31191
published: '2026-12-18'
collected: '2026-12-21'
category: Eval
direction: 自动基准合成 · Agent 评估
tags:
- Agent Evaluation
- Benchmark Generation
- Long-Horizon Tasks
- Reproducibility
- Verifiers
one_liner: 自动从论文、代码和数据合成可验证长程 Agent 任务，利用执行日志与中间结果自修复复现实验并构建验证器
practical_value: '- **任务验证器自动化**：可借鉴基于复现证据（执行日志、中间输出）自动构建数值准确性与协议合规性验证器，降低长链路 Agent
  业务（如广告投放策略、促销价格计算）的人工评审成本。

  - **失败修复闭环**：采用 multi-step multi-shot，每一步用日志诊断失败、用已验证中间结果修复并重试，可迁移到 Agentic pipeline
  的自愈机制，如推荐系统数据清洗、特征工程步骤。

  - **显式约束检查**：发现 protocol violations、upstream error propagation、reasoning-execution
  inconsistency 是主要失败模式，可在业务 Agent 中增加协议约束校验和中间结果验证点，提升可靠性。

  - **自动回归测试集生成**：从已有论文/代码/数据自动生成任务的开源管线，可用于生成内部 Agent 回归测试集，结合专家抽检降低评测标注成本。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

动机：Agents' Last Exam (ALE) 能评估 AI Agent 在真实专家级工作流中的可验证表现，但依赖专家手工构建任务，难以扩展。

方法关键点：Paper2ALE 是一个 AI Agent 系统，从研究论文、代码和数据中自动生成可验证、长程科学任务。它采用 multi-step、multi-shot 方式复现实验：先执行论文中的计算步骤，用执行日志诊断失败；再利用已验证的中间结果修复并重试失败步骤。复现成功后，系统基于复现证据构建任务专属验证器，评估数值准确性和协议合规性。

关键结果：在数值方法与优化领域 9 篇论文的 24 个 workflow 中，18 个 Paper2ALE 任务直接通过专家评审（对比 best-of-three 独立合成仅 13 个），另有 4 个经小幅修改后通过。用 5 个前沿 Agent 系统各单次 rollout 评测，最好的系统只通过 22 个任务中的 10 个。失败分析揭示三类科学失败模式：协议违反、上游错误传播、推理与执行不一致。

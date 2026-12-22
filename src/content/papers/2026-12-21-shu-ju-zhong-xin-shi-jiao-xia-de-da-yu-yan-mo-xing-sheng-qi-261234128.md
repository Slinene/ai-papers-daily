---
title: A Data-Centric Perspective on the Lifecycle of Large Language Models
title_zh: 数据中心视角下的大语言模型生命周期综述
authors:
- Jun Rao
- Xuebo Liu
- Haotian Yan
- Junjie Shen
- Haosi Mo
- Yanghaopeng Dong
- Zihao Yan
- Ziyi Wang
- Zhilin Li
- Xiaojun Meng
affiliations:
- Institute of Computing and Intelligence, Harbin Institute of Technology, Shenzhen,
  China
- Huawei Large Model Data Technology Lab, China
- Huawei Noah’s Ark Lab, China
arxiv_id: '2612.34128'
url: https://arxiv.org/abs/2612.34128
pdf_url: https://arxiv.org/pdf/2612.34128
published: '2026-12-21'
collected: '2026-12-22'
category: LLM
direction: Data-Centric LLM 全生命周期
tags:
- Data-Centric AI
- LLM Lifecycle
- Data Curation
- Synthetic Data
- Data Selection
- Survey
one_liner: 提出三层数据框架并总结数据效用模型条件化等四类跨生命周期转变
practical_value: '- **数据效用不能只看静态指标**：同一份数据在不同模型、不同训练阶段价值差异很大。做电商推荐/广告的 LLM 数据筛选时，应建立「模型条件化」的数据评估回路，用当前
  target model 的 loss 或下游指标动态反馈，而不是只按困惑度、去重率等通用规则一刀切。

  - **合成数据要把人力从逐条标注转向任务规范和验证**：让 LLM 批量生成 query / 商品描述 / 对话轨迹，人工只负责定义高质量的 prompt 模板、约束条件，并抽样验收。该方法可迁移到广告文案生成、搜索改写、推荐理由的语料扩充，显著降低标注成本。

  - **Agentic 工作流可把「可执行环境」当作数据底物**：业务中构建 Agent 训练或评测数据时，不只记录静态对话轨迹，而是保留环境状态、工具返回、最终结果，形成可回放、可干预的交互数据，有利于离线
  RL 和错误归因。

  - **推理时数据优化和训练同等重要**：RAG 检索、候选 item 筛选、上下文排序等不应固定不变，而应根据 query、当前模型行为自适应调整。可以把「推理时候选选择」看作一个轻量学习问题，持续用线上反馈更新检索器或选择策略。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：数据决策贯穿 LLM 从预训练语料到推理时外部上下文的每个阶段，但分散在各子领域，缺乏统一框架。

**方法关键点**：围绕三个操作问题——有哪些数据资源或环境、如何创建或选择样本、模型如何消费它们——构建三层框架：Data Substrates、Data Creation and Selection、Data Ingestion Strategies。将其应用于预训练、后训练、推理、安全及 Agentic 系统，并明确区分「子集选择 vs 训练时采样」「数据集构建 vs 查询时检索」等易混边界。

**关键结果**：综述揭示四个跨生命周期的转变：① 数据效用越来越依赖模型条件而非静态属性；② 自动化合成将人类专长从实例级标注转移到任务规格与验证；③ Agentic 工作流把数据底物从静态轨迹扩展到可执行环境；④ 数据优化从参数训练延伸到自适应推理时检索与候选选择。同时提供来源链接的决策矩阵，汇总各层的适用条件、权衡与失效模式。

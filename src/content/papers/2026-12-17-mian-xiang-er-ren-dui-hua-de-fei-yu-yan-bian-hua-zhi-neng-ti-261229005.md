---
title: 'Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal
  Shifts in Dyadic Interaction'
title_zh: 面向二人对话的非语言变化智能体行为感知
authors:
- Junjie Chen
- Yanbin Hao
- Pengyu Liu
- Meng Wang
affiliations:
- Hefei University of Technology
arxiv_id: '2612.29005'
url: https://arxiv.org/abs/2612.29005
pdf_url: https://arxiv.org/pdf/2612.29005
published: '2026-12-17'
collected: '2026-12-20'
category: Other
direction: 多模态 Agent 行为感知与工具进化
tags:
- Agentic Perception
- Multimodal
- LLM
- Nonverbal Behavior
- Harness Evolution
- Zero-shot Transfer
one_liner: 用 Agent 主动探查对话非语言变化，并通过协同进化指南与工具实现跨模型零样本迁移
practical_value: '- 电商直播/短视频理解可借鉴 DyadKit 思路：把多模态流式信号（视觉、语音、文本）抽取成可查询的结构化数据，让 Agent
  按需主动检索，而不是一次性喂给模型；对长对话/直播切片定位、关键互动识别很有用。

  - 无引导 Agent 与人类一致性低、但 peer 一致性高，提示在业务中直接让 LLM 自由输出“用户意图/情绪”风险很大，必须提供明确 guideline
  或 few-shot 校准，否则容易产生系统性偏差。

  - Harness 进化机制可以迁移到 RAG 或 Agent 工具优化：同时进化简洁 prompt 指南和 Python 工具，比只调 prompt 更能提升发现与归因；冻结后跨模型
  zero-shot 迁移说明好的工具+指南组合不依赖单一 base model，适合做基础能力沉淀。

  - Motion cues alone 保留大部分视频时序召回，说明在直播/视频标注预算有限时，优先用运动特征做候选片段定位，再结合多模态做精判，能节省大量计算。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：面对面交流中很多未说出的含义通过短暂的非语言变化（视觉/声音偏离个人基线）传递，但此前方法要么做固定标签的片段分类，要么做通用视频问答，忽略二人互动上下文。

方法关键点：论文提出 Agentic Behavioral Perception，把行为观察变成对完整二人视频流的主动、上下文相关调查。构建 DyadKit——面向二人视频的多模态抽取与查询引擎，以及 SubtleLens——用于 harness 进化的受控测试床。实验使用成本高效的 frontier LLMs，在留出对话上评估。

关键结果：未引导 Agent 与同侪 Agent 的一致性远高于与人类标注一致性，遗漏多数人类认为的 shift；不加引导地暴露全部多模态信号并不能比单独视频提升归因，但仅用运动线索仍能保持大部分视频时间召回；受控进化中，一个 editor 共同进化出简洁指南和 Python 工具，同时提升发现与归因；在单一 base model 上进化得到的冻结 harness 能零样本迁移到不同模型家族，既提升第三方视角 shift 检测，也提升隐藏的自我报告一致性；进化后的工作流统一了检测器使用和视觉批处理，但宽泛 shift 发现与低预算显著性排序仍是开放难题。

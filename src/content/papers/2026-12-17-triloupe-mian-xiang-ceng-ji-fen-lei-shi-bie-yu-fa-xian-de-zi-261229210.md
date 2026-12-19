---
title: 'TriLoupe: A Self-Evolving Multimodal Reasoning Agent for Hierarchical Taxonomic
  Identification and Discovery'
title_zh: TriLoupe：面向层级分类识别与发现的自进化多模态推理智能体
authors:
- Jiawei Wang
- Shenghao Wang
- Zexin Huang
- Peijie Ye
- Chuanqi Wang
- Qiwei Ma
- Quanlin Chen
- Zheqi Lv
- Xueqi Li
- Da Cao
affiliations:
- National University of Singapore
- Hunan University
- Shenzhen University
- Sun Yat-sen University
- Cornell University
arxiv_id: '2612.29210'
url: https://arxiv.org/abs/2612.29210
pdf_url: https://arxiv.org/pdf/2612.29210
published: '2026-12-17'
collected: '2026-12-19'
category: Multimodal
direction: 多模态Agent自进化推理
tags:
- Multimodal Agent
- Self-Evolution
- Hierarchical Classification
- Taxonomic Identification
- Evidence Reasoning
one_liner: 提出自进化多模态推理 Agent TriLoupe，联合图像、DNA 与分类文本证据，达到最优层级识别与发现
practical_value: '- 多模态证据渐进检索与工具化比较：在电商商品理解/类目预测中，可设计类似 taxonomy harness 的工具集，让 LLM
  逐步检索图像、文本、结构化属性，而不是一次性拼接；对细粒度区分（如相似商品款式）更有帮助。

  - 自进化工具/技能迭代机制：记录每次推理轨迹、工具调用和得分，通过分析低分 case 自动修改工具描述或新增技能；该框架可用于优化推荐系统中的 LLM Agent
  pipeline（如 query 改写、商品知识检索），减少人工调 prompt。

  - 层级置信度决策：学习"在证据支持的最细层级作答"的策略，避免在低置信度时硬预测最细类目；在电商类目导航、属性预测中可返回粗粒度类别或"未分类"结果，降低 badcase。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：昆虫多样性调查中标本积累快于专家鉴定，现有自动方法依赖固定证据，不能联合图像/DNA/分类文本推理，也不能在相似物种场景下主动获取更多证据。

方法关键点：
- TriLoupe 是一个自进化多模态推理 Agent，接收图像、DNA 或配对查询，输出证据支持的最细粒度分类。
- 渐进式三模态证据推理：通过 taxonomy harness 中的工具与技能逐步检索参考证据，支持模型直接比较或基于特征工具计算，联合可用模态。
- Taxonomy harness 自改进：把 harness 版本、推理轨迹和得分记录到进化历史图，迭代执行分析、进化、评估，优化工具与技能，同时提升已知物种识别和新物种发现。
- 构建 BIOSCAN-Nova 基准（基于 BIOSCAN-5M），首个面向层级分类识别与发现的多模态评测。

关键结果：在 BIOSCAN-Nova 上，TriLoupe 在图像查询和 DNA 查询两种设置下均取得最高的联合识别与发现分数。

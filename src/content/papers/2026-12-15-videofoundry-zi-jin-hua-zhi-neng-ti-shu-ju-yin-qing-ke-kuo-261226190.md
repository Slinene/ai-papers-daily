---
title: 'VideoFoundry: A Self-Evolving Agentic Data Engine for Scalable Video Collection
  and Annotation'
title_zh: VideoFoundry：自进化智能体数据引擎，可扩展视频收集与标注
authors:
- Seohyun Lee
- Dohwan Ko
- Jihwan Park
- Jinyoung Park
- Sihyeon Kim
- Joonmyung Choi
- Jaewon Chu
- Heera Kim
- Noo-ri Kim
- Minho Kim
affiliations:
- KAIST
- Korea University
- Hanwha Vision
arxiv_id: '2612.26190'
url: https://arxiv.org/abs/2612.26190
pdf_url: https://arxiv.org/pdf/2612.26190
published: '2026-12-15'
collected: '2026-12-17'
category: Training
direction: 视频LLM训练数据引擎 · 自进化Agent
tags:
- VideoLLM
- Data Engine
- Self-Evolving
- Agentic Pipeline
- Video Annotation
- Training Data
one_liner: 自进化agentic数据引擎联合优化视频收集与标注，通过verifier反馈迭代提升VideoLLM领域适配效果
practical_value: '- 自进化数据闭环：在电商短视频/商品视频理解中，可借鉴 collector 与 annotator 双循环设计，用验证集上的错误模式动态调整数据检索
  query 和标注规则，替代一次性标注，持续提升训练数据质量。

  - 成本效益显著：论文显示自动标注比人工便宜10.3倍、快6.9倍，且性能高10.9%。对需要大规模视频标注的推荐/搜索场景（如商品视频标签、内容审核）可直接采用
  LLM-agent 标注 + verifier 过滤的流水线，节省成本同时保持质量。

  - verifier 设计是核心：论文中 verifier 对目标 VideoLLM 表现进行评估，再反馈给采集和标注策略。在业务中可对应离线评估指标或线上 A/B
  指标，作为数据引擎的奖励信号，驱动策略自进化。

  - 领域自适应冷启动：仅需 benchmark 描述即可自动采集和标注相关视频，适用于电商新品类/新场景的快速冷启动，无需人工整理视频池，降低数据构建门槛。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：VideoLLM 适配新领域需要大量相关视频和可靠标注，人工构建成本高；现有 agentic 管道依赖预收集视频池和固定标注策略，缺乏目标 VideoLLM 的反馈，导致标注质量与下游任务可能脱节。

**方法关键点**：提出 VideoFoundry，一个自进化 agentic 数据引擎，包含视频收集器（Video Collector）和视频标注器（Video Annotator）。收集器从 YouTube 检索视频，根据 verifier 对视频相关性的评估迭代优化搜索 query；标注器生成标注，并根据 verifier 对目标 VideoLLM 在验证集上性能的评估，动态调整标注策略。两个环节形成闭环，仅需 benchmark 文本描述即可启动。

**关键结果**：在两个 backbone VideoLLM（如 LLaVA-Video、Qwen2-VL）上，覆盖机器人、医学、视频异常检测等六个基准，VideoFoundry 显著优于固定标注策略或预收集视频的 agentic 基线；与人工标注相比，性能提升 10.9%，成本降低 10.3 倍，速度快 6.9 倍。

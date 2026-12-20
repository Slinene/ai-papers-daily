---
title: 'Watch Continuously, Answer Selectively: Gating VLMs for Proactive Streaming
  Video Understanding'
title_zh: 持续观看，选择性回答：面向主动流式视频理解的门控框架
authors:
- Pan Wang
- Rohan Sarkar
- Lipeng Ke
- Abhishek Sharma
- Debashish Pal
- Nataraj Jammalamadaka
- Huajun Ying
- Sankar Venkataraman
- Jingtong Hu
affiliations:
- University of Pittsburgh
- Amazon
arxiv_id: '2612.25971'
url: https://arxiv.org/abs/2612.25971
pdf_url: https://arxiv.org/pdf/2612.25971
published: '2026-12-16'
collected: '2026-12-20'
category: Multimodal
direction: 流式视频理解 · 主动问答门控
tags:
- Proactive Streaming
- VLM
- Gating
- Hierarchical Memory
- Training-free
- Answer Timing
one_liner: 训练无关的 StreamingWAS 框架，用层次记忆和轻量门控决定流式 VLM 何时回答，同时提升正确性与及时性
practical_value: '- 流式场景下把“何时应答”作为显式决策：借鉴其 gating 思想，在直播电商、视频广告实时理解中，不固定每帧/每秒都触发模型，而是用轻量控制器评估当前上下文的充分性，减少无效解码和
  GPU 浪费。

  - 层次记忆系统可迁移到多模态 Agent 的长视频/实时流处理：显式分层保留关键帧/关键片段，兼顾信息完整性与上下文长度，避免 KV cache 无限膨胀。

  - PAS 这类联合评分指标可引入到主动问答/推荐系统的离线评估，不仅看答案对错，还看响应时机是否合适，更贴近实时产品体验。

  - 训练无关的模块化设计：直接冻结已有 VLM 并外挂控制模块，适合业务中快速验证主动理解能力，无需额外训练成本。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

动机：传统视频问答假设 query 提出时相关 clip 已存在，但主动流式场景中 query 可能先于事件出现，模型需自行判断何时已有足够证据作答；过早回答不可靠，过晚失去主动性，无变化时重复回答浪费计算。

方法关键点：StreamingWAS 是一个 training-free 框架，基于 frozen VLM，设计层次记忆系统显式选择保留哪些视觉信息并随时间累积，配合轻量 gating 机制决定最优回答时机；并提出 Proactive Answering Score (PAS) 联合评估答案正确性与响应时机。

关键结果：在多个 proactive streaming benchmarks 和不同 VLM 骨干上，StreamingWAS 相比流式 baseline 提升 proactive answering quality，同时减少视觉输入处理量和冗余 decoder 调用，证明显式响应控制可无需训练地同时改善正确性与及时性。

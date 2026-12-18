---
title: Quantifying Modality Contribution in Continuous User Memory
title_zh: 量化连续用户记忆中不同模态的贡献
authors:
- Yurii Laba
- Kyrylo Yemets
- Viktor Zozulia
- Yana Kurliak
- Mariya Hirna
affiliations:
- MacPaw AI&Research, Kyiv, Ukraine
- The Machine Learning Lab, Ukrainian Catholic University, Lviv, Ukraine
- Department of Artificial Intelligence, Lviv Polytechnic National University, Lviv,
  Ukraine
arxiv_id: '2612.29118'
url: https://arxiv.org/abs/2612.29118
pdf_url: https://arxiv.org/pdf/2612.29118
published: '2026-12-17'
collected: '2026-12-18'
category: Agent
direction: 持续用户记忆的模态选择与命题合并
tags:
- User Memory
- Multimodal
- LLM
- VLM
- Proposition Merging
- Desktop Agent
one_liner: 在桌面 Agent 连续多模态轨迹中评估 Screen/OCR/Accessibility/交互元数据对记忆的贡献，并比较命题合并策略
practical_value: '- 在构建用户长期记忆或 Agent 用户画像时，不要默认只用文本；可先做模态贡献量化，Screen/OCR 单独最稳，Accessibility+交互元数据则是在性能与计算开销间最平衡的组合，适合在线部署。

  - 借鉴其命题合并策略：对重复观测区分冗余、更新、循环信息，能抑制 memory 膨胀，同时保留用户行为的新变化和周期性模式，这对电商推荐中的兴趣漂移与周期性偏好建模很实用。

  - 如果业务中已有屏幕、OCR、行为埋点等多源用户信号，可按 pairwise combination 方式快速评估互补性，选择增益明显且推理成本可控的模态对。

  - 该研究为 Agentic IR 的用户记忆压缩提供了工程化思路：先用轻量模态做过滤，再对高价值快照做深度编码，能降低持续运行成本。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：个性化桌面 Agent 需要把连续、多模态的用户活动轨迹压缩成紧凑且可检索的 memory，但哪些模态最有用、模态之间如何互补、重复观测怎样合并而不丢失更新和周期性行为，仍不清楚。

**方法关键点**：评估四种桌面模态——screen pixels、OCR text、accessibility trees、interaction metadata，单独及两两组合；并比较四种 proposition-merging 策略，目标是在减少冗余、融入时间信息的同时控制 memory 增长。合并策略需区分重复观测中的冗余、更新与循环信息。

**关键结果**：Screen 和 OCR 是单独模态中准确率和稳定性最高的；所有 pairwise 组合都能进一步提升。Accessibility trees 与 interaction metadata 的组合在性能和计算效率之间取得最佳平衡。结论是模态选择决定 capture 什么用户知识，consolidation 决定什么能随时间保留，二者共同构成紧凑且有用的用户表示。

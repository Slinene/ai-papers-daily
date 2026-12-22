---
title: 'Ichnia: From General to Medical Deep Research'
title_zh: Ichnia：从通用到医疗的深度研究智能体
authors:
- The Ichnia Project Team
arxiv_id: '2612.34550'
url: https://arxiv.org/abs/2612.34550
pdf_url: https://arxiv.org/pdf/2612.34550
published: '2026-12-20'
collected: '2026-12-22'
category: Agent
direction: 深度研究 Agent 架构与训练
tags:
- Deep Research Agent
- Medical Evidence Synthesis
- Structured State
- RL Training
- Context Compression
- Source Traceability
one_liner: 35B-A3B 深度研究智能体家族，用结构化状态+一致性校验+SFT/RL 在通用与医疗基准领先同规模模型
practical_value: '- 可将 Ichnia 的结构化研究状态（候选答案、支持/冲突证据、开放问题）迁移到电商导购/选品 Agent：压缩长上下文时保留关键决策要素，避免多轮搜索后丢失备选商品或用户偏好证据。

  - 状态更新与工具输出一致性校验+来源溯源，适合广告文案生成、选品理由、搜索 query 改写等需可靠依据的场景，降低 LLM 幻觉和证据漂移。

  - SFT+RL 轨迹筛选的三个维度（事实准确性、证据支持、搜索质量）可直接用于训练电商搜索/推荐助手：奖励模型不仅看最终答案，还考察搜索过程质量和证据引用。

  - Query reformulation 与搜索/阅读动态平衡机制可借鉴到多轮购物对话 Agent：根据用户反馈自动改写检索词，并在浏览列表和查看商品详情之间动态分配步数。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：深度研究智能体需要多轮搜索、阅读和综合证据，医疗场景还要求评估证据强度、适用性并判断是否更新临床建议，长上下文压缩容易丢失关键信息。

方法关键点：Ichnia 是 35B-A3B 参数规模的两个模型。核心是维护结构化研究状态，记录候选答案、支持/冲突证据和开放问题；每次状态更新都对照工具输出做一致性检查，保证来源可追溯。训练用 SFT + RL，在多步研究轨迹上按事实准确性、证据支持度和搜索质量选择样本。Ichnia-med 额外使用医学文献策展数据，并训练医疗证据综合与指南更新能力。

关键结果：Ichnia-base 在 40B 参数以下智能体中六项通用基准领先，BrowseComp 88.1%，带工具 HLE 文本子集 63.5%；Ichnia-med 在 MedProbeBench 指南生成 52.4/100、GuideEvo-Bench 指南修订 20.8/100，领先紧凑模型并在各自基准上超过三个更大开源模型中的两个。执行轨迹分析显示模型能根据新线索改写查询，并动态平衡搜索与阅读。

---
title: 'EviLoom: Query-Time Evidence Weaving from Multimodal Memory'
title_zh: 查询时从多模态记忆编织证据的框架
authors:
- Dannong Xu
- Xinjiang Wang
- Jinglu Wang
- Zongyu Guo
- Yan Lu
affiliations:
- The Australian National University
- Microsoft Research Asia
arxiv_id: '2612.26268'
url: https://arxiv.org/abs/2612.26268
pdf_url: https://arxiv.org/pdf/2612.26268
published: '2026-12-16'
collected: '2026-12-17'
category: RAG
direction: 多模态记忆查询时证据检索与编织
tags:
- Multimodal Memory
- RAG
- Retrieval
- Evidence Weaving
- Long-term Memory
- Query-time
one_liner: 离线保留原始多模态记录，查询时动态检索、时空补全并整合有界证据，效果SOTA且在线成本降低5.6倍以上
practical_value: '- 延迟绑定多模态记忆：离线只建索引、保留原始图片/日志，不预计算关系图或摘要；待用户 query 到来后再动态拉取相关证据，避免离线关系固化带来的无关记录和关键视觉细节丢失。电商客服/导购
  Agent 可对商品图、订单截图、会话图片保留原文件，查询时再决定补充哪些。

  - 锚点+时空局部补全：检索命中的图片/事件作为锚，自动拉取同一时间段和地点附近的其他记录，构成完整证据链。可借鉴到推荐会话建模：用户关键行为附近的时间窗/地理位置内补充多模态上下文，提升
  Agent 回答准确性。

  - 固定预算证据整合 + 读源媒体：在 LLM 上下文有限时选择有界关键证据集，并让模型直接读原始多模态输入而非预先生成的文字描述，既降低在线调用成本（实验中至少
  5.6 倍），又避免压缩损失。适合线上 Agent/RAG 工程，用轻量选择器替代全量长上下文。'
score: 7
source: arxiv-cs.CV
depth: abstract
---

**动机**：多模态记忆系统需要在记录采集很久后回答问题，事先无法知道查询会需要哪些记录与视觉细节。离线预先建立关联和描述容易带入无关记录，且压缩描述会丢失关键视觉信息。

**方法关键点**：框架离线阶段仅构建可搜索记录并保留原始媒体，不预计算关系。查询阶段先进行多轮检索，定位推理依赖的记录；再以其中的图像为锚，在时间和地点邻近范围内补全相关记录；随后通过整合步骤在固定预算内保留关键项，形成有界证据集；最终回答器直接读取该集合的原始多模态来源，而非仅依赖离线描述。

**关键结果**：在个人长期记忆基准 ATM-Bench 和通用多模态检索基准 MultiHaystack 上，开源与专有 backbone 下均取得 SOTA；ATM-Bench 整体分数最高提升 3.8 个百分点，在线成本相对最强基线降低至少 5.6 倍。

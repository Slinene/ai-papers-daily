---
title: 'Accept, Repair, or Restart: Step-Level Risk-Aware SLM-LLM Collaboration'
title_zh: 接受、修复或重启：步骤级风险感知的SLM-LLM协作
authors:
- Hongyi Yang
- Ke Ma
- Yanshan Li
- Linhui Dai
- Yangxue Li
- Lizheng Zu
- Pan Zhou
affiliations:
- Shenzhen University
- Singapore Management University
arxiv_id: '2612.07094'
url: https://arxiv.org/abs/2612.07094
pdf_url: https://arxiv.org/pdf/2612.07094
published: '2026-12-03'
collected: '2026-12-17'
category: MultiAgent
direction: SLM-LLM协作·步骤级风险决策
tags:
- SLM-LLM collaboration
- risk-aware
- step-level reasoning
- adaptive intervention
- cost-quality tradeoff
one_liner: 提出步骤级风险感知动态动作分配框架，在SLM-LLM协作中根据步骤推理风险选择接受、局部修复或整体重生成
practical_value: '- 电商搜索/推荐场景中，小模型先产生 query 理解、推荐理由或生成式文案，部署步骤级风险评估（如中间 token 熵、置信度分布）来决定是否调用大模型，比仅看最终响应置信度更早发现潜在错误，降低错误累积。

  - 借鉴 RADA 的「接受/局部修复/整体重生成」三类动作，可将生成结果按失败模式分类：仅局部错误时只对相关片段重新生成，避免整体重跑带来的高延迟；只有全局风险高时才整体升级到大模型，节省算力。

  - 使用校准过的历史动作质量估计动态调整升级阈值，可避免固定阈值在流量分布变化时失效，适合电商大促等数据漂移场景下的自适应资源调度。

  - 该框架的步骤级风险建模思路可迁移到 agent 多步工具调用中：每一步工具输出后评估风险，决定继续、局部修正还是重启任务，提升复杂 agent 工作流的鲁棒性。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：LLM-SLM 协作通常基于响应级置信度或固定升级规则决定是否调用强模型，忽略推理轨迹中间的步骤级失败，且对不同失败模式缺乏针对性干预，导致要么过度计算要么错误累积。

方法关键点：RADA 将 SLM-LLM 协作建模为风险感知多动作决策问题。它联合建模全局响应可靠性和步骤级推理风险，判断何时需要 LLM 介入；使用校准过的历史动作质量估计自适应调整介入标准；根据识别出的失败模式，在局部修订（Repair）和整体重新生成（Restart）之间选择干预范围，同时保留直接接受（Accept）低成本路径。

关键结果：在数学与通用推理基准、多组 SLM-LLM 配对中，RADA 在对比协作方法里取得最高平均准确率；数学推理平均准确率比最强基线最多提升 4.33 个百分点，并维持良好的准确率-计算权衡。

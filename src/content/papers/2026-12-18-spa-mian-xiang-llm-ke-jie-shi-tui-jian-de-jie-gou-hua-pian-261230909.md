---
title: 'SPA: A Structured Preference Attribution Framework for LLM-Based Explainable
  Recommendation'
title_zh: SPA：面向 LLM 可解释推荐的结构化偏好归因框架
authors:
- Yuxiang Li
- Yixin Song
- Dazhong Shen
- Chao Wang
affiliations:
- University of Science and Technology of China
- Nanjing University of Aeronautics and Astronautics
- State Key Laboratory of Cognitive Intelligence
arxiv_id: '2612.30909'
url: https://arxiv.org/abs/2612.30909
pdf_url: https://arxiv.org/pdf/2612.30909
published: '2026-12-18'
collected: '2026-12-21'
category: RecSys
direction: LLM 可解释推荐 · Shapley 归因
tags:
- Explainable Recommendation
- LLM4Rec
- Shapley Attribution
- Preference Factors
- Review-based Recommendation
one_liner: 提出 SPA，用结构化偏好因子与 Shapley 归因量化每条偏好线索对推荐的支撑，再注入 LLM 实现联合推荐与解释生成
practical_value: '- 从用户评论/反馈中抽取结构化偏好因子（aspect, opinion, polarity, context），替代直接把长文本拼进
  LLM prompt；电商场景可对商品评论、客服对话做同样结构化，作为解释候选或排序特征。

  - 用轻量级 factor-conditioned scorer + Shapley attribution 评估每个偏好因子对当前 user-item 交互的支撑强度，而非仅看语义相关性；推荐解释/理由生成时可借鉴该思路过滤掉流畅但无关的线索。

  - 将选中因子、带符号归因信号、scorer 交互表示分别通过 continuous embedding 与 textual prompt 注入 LLM；工程上可设计
  prompt + hidden state 混合注入，让解释与预测决策对齐。

  - 整体框架 scorer 轻量、归因可离线计算，线上只需对候选因子打分后注入 LLM，适合低延迟的电商推荐解释服务。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：LLM 可同时做推荐和生成个性化解释，但流畅的解释未必反映与具体 user-item 交互最相关的偏好证据。已有方法常聚合多个偏好线索或主要基于语义相关性选择线索，没有显式评估每个线索对当前推荐的支撑。

方法关键点：SPA 分为三步。1) 生成结构化偏好因子，保留细粒度的 aspect、opinion、polarity 和 context 信息；2) 训练轻量级 factor-conditioned scorer，并用 Shapley attribution 量化每个因子对当前预测的交互特定贡献；3) 将选中的因子、带符号归因信号以及 scorer 产生的交互表示，分别通过 continuous 和 textual conditioning 注入 LLM，实现联合推荐与决策对齐的解释生成。

关键结果：在两个 review-based 数据集上的实验显示，SPA 同时提升推荐性能和解释质量；消融实验验证各组件有效性，归因分析表明生成的解释能更好地捕捉交互相关的细粒度偏好。

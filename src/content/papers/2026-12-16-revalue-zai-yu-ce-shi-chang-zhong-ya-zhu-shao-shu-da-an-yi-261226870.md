---
title: 'ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity
  and Improves Multi-Agent Reasoning'
title_zh: ReValue：在预测市场中押注少数答案以降低从众偏差并提升多智能体推理
authors:
- Justin Chih-Yao Chen
- Zaid Khan
- Joykirat Singh
- Runchu Tian
- Hyunji Lee
- Elias Stengel-Eskin
- Mohit Bansal
affiliations:
- UNC Chapel Hill
- The University of Texas at Austin
arxiv_id: '2612.26870'
url: https://arxiv.org/abs/2612.26870
pdf_url: https://arxiv.org/pdf/2612.26870
published: '2026-12-16'
collected: '2026-12-17'
category: MultiAgent
direction: 多智能体协作 · 预测市场聚合答案
tags:
- multi-agent
- prediction market
- self-consistency
- test-time compute
- reasoning
- LLM
one_liner: 提出 ReValue 框架，让智能体在预测市场中对候选答案下注，使少数正确答案获得更高收益，优于多数投票和讨论
practical_value: '- 在电商搜索相关性标注、商品类目预测、属性抽取等需要高精度且错误成本高的场景中，可用 ReValue 的价格机制替代简单多数投票，保留少数但可能是正确的判断，降低从众导致的聚合误差。

  - 无需训练即可叠加在现有多个 LLM 采样或异构模型输出上，工程实现只需为每个候选答案维护动态价格，复杂度低，可直接融入当前多智能体推理流水线。

  - 用少量带标签样本训练轻量路由器（如逻辑回归）判断当前输入下市场法是否优于投票，实现自适应聚合策略，在成本可控的情况下进一步提升准确率。

  - 适用于搜索意图歧义、广告审核、敏感类目识别等少数正确答案容易被多数投票淹没的场景，利用价格信号捕获答案置信度，减少正确少数被丢弃的概率。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：多智能体推理常通过多数投票或讨论聚合答案，但两者各有缺陷。多数投票会丢弃不在多数中的正确答案；讨论则让智能体趋向于从众，即使多数答案是错误的。在困难问题上，正确答案往往只出现一两次，而错误答案重复出现。

**方法关键点**：受预测市场机制启发，提出 ReValue，一种无需训练的框架。ReValue 开设一个市场，其价格跟随每个答案出现的频率变化：少数答案价格低，一旦正确则回报高。智能体根据对答案的置信度下注，市场聚合后的决策不再简单服从多数，而是给予少数潜在正确答案更高权重。

**关键结果**：在七个 benchmark 和三个开源模型上，ReValue 超过单模型与多智能体基线，相比最强基线在 HLE 提升 3.7%，BeyondAIME 提升 6.0%，ARC-AGI-1 提升 8.6%，ARC-AGI-2 提升 18.5%。在 HLE 上，ReValue 比讨论恢复更多正确的少数答案（53.9% vs. 47.1%），推翻正确多数的频率不到讨论的一半（6.4% vs. 15.4%）。进一步用少量标注数据即可预测市场何时优于简单投票，通过路由选择可再提升准确率。

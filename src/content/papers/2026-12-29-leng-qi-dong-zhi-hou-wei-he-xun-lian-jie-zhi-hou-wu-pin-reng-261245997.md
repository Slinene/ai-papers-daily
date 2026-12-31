---
title: 'After Cold Start: Why Post-Cutoff Items Still Miss the Candidate List'
title_zh: 冷启动之后：为何训练截止后物品仍缺席候选列表
authors:
- Xiang Chen
- Kong Wang
affiliations:
- Tongji University
- Hunan University
arxiv_id: '2612.45997'
url: https://arxiv.org/abs/2612.45997
pdf_url: https://arxiv.org/pdf/2612.45997
published: '2026-12-29'
collected: '2026-12-31'
category: RecSys
direction: 冷启动后候选检索的时序评估
tags:
- candidate retrieval
- cold start
- graph traversal
- temporal evaluation
- post-cutoff items
- popularity
one_liner: 大规模重放揭示图检索中 post-cutoff 物品漏召的两类失败模式，并提出选择性扩展邻居策略
practical_value: '- 候选生成阶段为 post-cutoff 物品单独设计实时召回通道：不要仅依赖训练截止前构建的静态图，可加入基于最近交互的实时边或流行度通道，因为
  97.49% 的 miss 无任何流提出。

  - 邻居扩展不要盲目增加上限：只选择性加入 post-cutoff 邻居能提升新物品覆盖率 0.393-4.127 点，而同时加入 pre-cutoff 邻居会额外损失
  0.261-6.062 点；在线服务中可对邻居截断做时间感知筛选。

  - 评估/离线重放应区分 pre-cutoff 与 post-cutoff 目标，分别统计覆盖率与 NDCG 变化，否则会掩盖新物品漏召回问题。

  - 即使使用个性化路径，简单 recent popularity 仍然可能在特定域胜出，建议保留 popularity 基线并与个性化路径做固定槽对比后再决定召回策略。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：训练截止后新物品（post-cutoff）冷启动后仍难以进入候选列表，但此前缺乏系统的归因分析。  
**方法关键点**：在 6 个领域重放 575,488 次日推荐请求，聚焦 148,869 个至少有 20 次交互的目标事件；模拟 32 邻居锚点 + 两跳图检索，检查 top 120 候选列表中的召回失败模式。进一步通过事后实验控制 rank 33-64 邻居进入，比较 pre/post-cutoff 邻居扩展策略；并用固定槽测试比较 personal paths、donor paths、recent popularity。  
**关键结果**：54.62% 的目标错过 top 120；97.49% 的错过中没有任何召回流提出该物品。Steam/MovieLens 多数 miss 有直接边但 rank>64，四个 Amazon 类别多数缺乏直接边。只加入 post-cutoff 邻居提升用户平均覆盖率 0.393-4.127 个百分点，同时加入 pre-cutoff 邻居相对损失 0.261-6.062 个百分点。Steam 上选择性扩展恢复 4,281/4,330 个之前全扩展丢失的命中；但 selective expansion 对 pre-cutoff 物品的 NDCG@10 在所有域下降。固定槽测试中 personal paths 在所有六个域击败 donor paths，但 recent popularity 仍具优势：在 Industrial and Scientific 上 popularity 优于 personal paths 1.8921 分（95% CI [1.4813, 2.3071]）。

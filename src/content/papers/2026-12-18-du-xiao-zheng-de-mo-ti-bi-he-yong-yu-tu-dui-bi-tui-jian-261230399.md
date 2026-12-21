---
title: Degree-Corrected Motif Closure for Graph Contrastive Recommendation
title_zh: 度校正的模体闭合用于图对比推荐
authors:
- Muhammad Naeem
- Jian Yu
- Zardad Khan
- Pola Wang
- Zhizhong Liu
- Guiling Wang
affiliations:
- Auckland University of Technology
- United Arab Emirates University
- Yantai University
- North China University of Technology
arxiv_id: '2612.30399'
url: https://arxiv.org/abs/2612.30399
pdf_url: https://arxiv.org/pdf/2612.30399
published: '2026-12-18'
collected: '2026-12-21'
category: RecSys
direction: 图协同过滤 · 对比学习 · 去流行度偏差
tags:
- graph-contrastive-learning
- motif-closure
- degree-null-model
- popularity-bias
- LightGCN
- collaborative-filtering
one_liner: 用度保持零模型过滤流行度导致的伪模体，保留有信息高阶结构做图对比推荐
practical_value: '- 在电商推荐场景中，可将 motif 闭合与度保持零模型结合，过滤头部商品/爆款带来的伪共现模式，缓解 popularity
  bias，适合大促、热搜词等流量高度集中的场景。

  - 工程上可离线构建“稀疏 motif 增强图视图”，只保留显著超出度零期望的高阶结构，再用 LightGCN 等轻量 backbone 训练，计算量可控且噪声更低。

  - 图对比学习部分，把保留后的 motif 图视图与原始交互图做对比正则，能提升 embedding 对高阶协同信号的利用，可作为现有 GNN 推荐模型的即插即用组件。

  - 对用户-商品异构图或 session graph，可复用“degree-corrected surprisal”思想，评估任意子图结构的统计显著性，从而设计更鲁棒的召回或构图策略。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**  
图推荐模型通常通过高阶邻域传播协同信号，但存在稀疏交互敏感与流行度偏差：高连接度商品会频繁出现在各类局部子图/motif 中，难以区分观测到的 motif 是真实信息还是仅由节点度导致。  

**方法关键点**  
提出 Degree-Null Motif Surprisal Closure 模型：对每个 motif 闭合作度保持零模型下的统计检验，仅保留显著超出流行度效应的闭合结构，形成稀疏 motif 增强图视图；将该视图与 LightGCN 风格推荐主干融合，并用 ranking loss + 图对比正则进行优化。  

**关键结果**  
论文摘要未给出具体量化指标，但强调方法能保留有用的高阶 motif 信号，同时降低热门物品带来的噪声信号。

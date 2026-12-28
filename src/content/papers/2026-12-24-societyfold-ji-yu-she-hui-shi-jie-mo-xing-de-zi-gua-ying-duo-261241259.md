---
title: 'SocietyFold: Adaptive Multi-Scale Simulation with a Social World Model'
title_zh: SocietyFold：基于社会世界模型的自适应多尺度模拟
authors:
- Yuqi Chen
- Sixuan Li
- Qinglin He
- Xueai Li
- Henry Hengyuan Zhao
- Arden Sun
- Sijie Hu
- Zhan Lin
- Yunfeng Cai
- Bin Zhu
affiliations:
- The University of Hong Kong
- Peking University
- National University of Singapore
- Tsinghua University
- Beijing Institute of Mathematical Sciences and Applications
arxiv_id: '2612.41259'
url: https://arxiv.org/abs/2612.41259
pdf_url: https://arxiv.org/pdf/2612.41259
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 社会模拟 · 多尺度预测与自适应推理
tags:
- Social Simulation
- Multi-Scale
- LLM
- Cross-Scale Reasoning
- World Model
- Token Efficiency
one_liner: 训练统一社会世界模型，跨尺度聚合与分配使自适应推理在误差降低61%的同时节省93.4% token
practical_value: '- **多尺度统一建模**：把个体行为预测、细分群体统计、整体大盘指标放进同一个底座模型，通过 bottom-up 聚合和 top-down
  分配共享表征。推荐系统可类比用户级 CTR、人群/类目转化率、全站 GMV 的联合建模，减少多套模型维护成本。

  - **自适应推理降本**：先做宏观/群体预测，再根据预估值选择性对少量个体做精细推理，类似推荐中“粗排筛选候选再精排”，或 Agent 决策中先做全局判断再挑关键用户/商品深入分析，能大幅降低
  LLM 调用 token。

  - **跨尺度联合训练提升稀疏场景**：同时学习 micro/group/macro 三个尺度目标，可改善冷启动和长尾个体预测。业务中做用户增长、广告人群包预估、活动效果预测时，可以加入人群聚合信号辅助个体模型训练。

  - **级联传播网络作为数据闭环**：TRACE-TREE 构建 10k 级联与 22.1M 账户网络，说明传播结构可显著提升预测能力。电商可借鉴构建用户行为传播/社交影响图谱，尤其在高佣分销、拼团、内容种草扩散场景。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：大模型做社会模拟常面临两难——逐个体推理准确但 token 消耗巨大，聚合统计便宜但丢失个体交互细节。论文发现学习个体动作预测能改进群体预测，但准确社会模拟并不需要推理每个个体。

**方法关键点**：提出 SocietyFold，训练统一社会世界模型 SWM。训练阶段采用 Cross-Scale Social Reasoning，从同一批观测转移中自底向上生成 micro（个体动作）、group（群体计数）、macro（人口统计）三层监督信号，联合 SFT 与 RL 微调。推理阶段自顶向下：宏观预测指导群体预测，群体预测再分配选择哪些个体需要精细推理，形成自适应多尺度推理。同时构建 TRACE-TREE 数据集，将 10,000 个信息级联关联到 22.1M 账户网络。

**关键结果**：联合多尺度微调在三个尺度均优于单尺度训练。SocietyFold-4B 在下一代分享数的 MAE 上比 9 个通用大模型最佳零样本结果低 29.4%；在 11 个话题、5 个语言群体上均优于两个高效模拟基线。从个体推理切换到自适应推理后，最终级联规模 MAE 降低 61%，token 消耗减少 93.4%。

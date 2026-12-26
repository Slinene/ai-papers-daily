---
title: 'Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects
  Violation Types, and What Fixes It'
title_zh: 审计饥饿：预算受限下 LLM Agent 监督忽视违规类型及其修复
authors:
- Aymen Fakhreddine
affiliations:
- Independent Researcher, Vienna, Austria
arxiv_id: '2612.41276'
url: https://arxiv.org/abs/2612.41276
pdf_url: https://arxiv.org/pdf/2612.41276
published: '2026-12-24'
collected: '2026-12-26'
category: Agent
direction: LLM Agent 审计预算多目标分配
tags:
- LLM agents
- audit allocation
- fairness
- multi-objective optimization
- budget-constrained oversight
one_liner: 发现按监视器分数排名审计会系统忽视某些违规类型，并提出多目标鲁棒线性规划修复
practical_value: '- 在预算有限的人工审核/标注中，不要只看总体召回或准确率，需按违规类型、风险等级分层监控最差类型指标；可建立监视器分数分层校准，识别互补盲点。

  - 混合排名和随机审核（如固定比例随机或 epsilon-greedy）比纯排名更鲁棒，尤其在类别不平衡时；实现简单，可先用随机抽样兜底发现未知或薄弱类型。

  - 对监视器（如 LLM judge）做信息增强或消融，能改善特定违规类型的排序能力，但可能把饥饿转移到其他类型；上线前应测试每个监视器在不同违规类型上的召回。

  - 多目标优化（总体召回 vs 最差类型召回）用分层线性规划或约束优化，可在电商/Agent 操作审计中恢复被忽视的违规类型，但仅在严重饥饿时才较优，常规场景简单混合够用。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**  
LLM agent 部署依赖廉价自动监视器 + 小预算人工审计，常按监视器分数排名分配审计。该策略在假定分布下最大化总体违规召回，但总体召回平均了不同违规类型，可能系统性地忽视某些类型。  

**方法关键点**  
使用三个 agent 环境、两个 worker 模型、10,800 条标注决策，比较两个廉价监视器（语义熵、LLM 法官）。发现：两者有互补盲点；按拟合似然比排名审计在每种预算下比随机审计更少抓到法官错过的类型，聚合指标无法揭示。法官消融显示一个盲点主要来自信息缺失：给出真实要求后，法官排名恢复正常；但修复可能将饥饿转移到另一个监视器错过的类型，且当 worker 违规由单一类型主导时，纯排名审计即使使用信息增强的监视器仍可能完全错过某些类型。  

**关键结果数字**  
多目标评估（总体召回 vs 最差类型召回）中，基于监视器分数分层的鲁棒线性规划在所有环境中恢复被饿死的类型，但其优势相对排名与随机审计的最佳混合仅在严重饥饿配置下显著；选择规则不比固定策略好。扩展数据集分析按预注册计划进行。

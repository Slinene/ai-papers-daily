---
title: 'CORNER: Sample-Efficient Assignment of Language Models in Agentic Workflows'
title_zh: CORNER：Agentic 工作流中语言模型的样本高效分配
authors:
- Aymen Echarghaoui
- Ramesh Johari
- Emily Fox
affiliations:
- Stanford University
arxiv_id: '2612.43049'
url: https://arxiv.org/abs/2612.43049
pdf_url: https://arxiv.org/pdf/2612.43049
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: Agentic workflow 模型分配优化
tags:
- Agentic Workflows
- Model Assignment
- Shapley Values
- Sample Efficiency
- LLM Routing
- Cost Optimization
one_liner: 用 Shapley 采样路径以 O(KL log K L) 次运行预测所有 stage-model 组合质量，显著降低评估成本
practical_value: '- 在电商搜索/推荐多阶段链路（query 改写→召回→粗排→精排→创意生成）中，可以用 CORNER 式采样路径替代枚举所有模型组合，用少量离线评估任务快速拟合各
  stage 不同模型的增益，找到预算内最优配置

  - 利用 Shapley values 对 stage 做贡献归因，识别对最终指标影响最大的节点，优先升级该节点的模型，指导模型迭代和资源分配

  - 当模型 ladder 按能力/成本排序（同系列不同尺寸或推理档位）时，中间模型增益可建模为最弱到最强增益的分数，通过 logistic 和父节点状态实现跨组合信息共享，提升样本效率

  - 工程实现上，预先随机采样 permutations 而非在线自适应，简单且易并行，适合离线评估 pipeline；只需存储端到端得分，无需中间标签'
score: 8
source: arxiv-stat.ML
depth: full_pdf
---

**动机**

Agentic workflow 将任务分解为多个 stage，每个 stage 可用不同 LLM。全用最强模型效果好但成本高，部分 stage 用弱模型可能足够。然而 K 个 stage、L+1 个候选模型产生 (L+1)^K 种分配，逐一评估需大量 runs。核心问题：如何在有限 compute 预算内找到最佳 stage-model 分配，不跑遍所有组合。

**方法关键点**

- 将 assignment 质量增益建模为 corners（全最弱/全最强模型）的混合：中间模型在某 stage 的增益被表示为最强模型增益的 learned fraction。
- 用 DAG 上的 Bayesian network 建模隐变量 Bk（该 stage 是否相当于最强模型），条件概率用 logistic 依赖父节点状态和模型特征。
- 通过采样随机 permutations 构造从全最弱到全最强的切换路径，路径上运行约 KL+1 个 assignments（含中间模型 swap），从端到端分数拟合参数，无需观测隐变量。
- 用 Shapley values 估计 corner gains，避免枚举 2^K corners；最终复杂度 O(KL log(KL)) 次运行/task，远低于 (L+1)^K。

**关键实验**

在 TAT-QA（K=3）、SWE-bench Verified（K=3）、BIRD-SQL（K=4）上，CORNER 达到与 exhaustive evaluation 相同的 regret 所需 runs 分别少约 5×、4×、8×。合成 workflow 20 stages、5 models 时差距达约 10^11×。混合模型家族 ladder 上无一致优势，但这类场景模型成本相近，非典型预算分配问题。

**最值得记住的一句话**

用 sampled permutations 和 Shapley values，只需 O(KL log(KL)) 次运行就能预测所有 stage-model 组合的效果，使大规模 workflow 的模型分配搜索可行。

---
title: 'Ruler-SI: Noise-Calibrated Adaptive Validation for Agent Self-Improvement'
title_zh: Ruler-SI：噪声校准的自适应验证用于 Agent 自我改进
authors:
- Ziming Li
- Jiatan Huang
- Xiaoguang Guo
- Xiao-ming Wu
- Zehong Wang
- Yanfang Ye
- Chuxu Zhang
affiliations:
- University of Connecticut
- Nanyang Technological University
- University of Notre Dame
arxiv_id: '2612.43788'
url: https://arxiv.org/abs/2612.43788
pdf_url: https://arxiv.org/pdf/2612.43788
published: '2026-12-26'
collected: '2026-12-30'
category: Eval
direction: Agent 自改进 · 自适应评估验证
tags:
- Adaptive Validation
- Evaluation Noise
- Self-Improving Agents
- Budget Allocation
- Statistical Testing
one_liner: 提出插件式自适应验证框架，按分数差与噪声分配评估预算，减少35%评估tokens且性能不降
practical_value: '- 在电商/推荐/Agent 场景迭代策略、prompt 或模型 checkpoint 时，用自适应评估替代固定样本量：根据候选与基线当前分数差动态分配评估流量或离线评估集，可大幅节省评估成本（论文减少
  35% tokens）。

  - 引入噪声校准思想：不同 query 类别、用户群或任务子集噪声不同，评估时应按任务方差动态分配样本，而非统一固定 budget。

  - 学习一个 gate 判断“继续评估是否可能改变接受/拒绝决策”，可作为线上 A/B 或离线评估的早停模块，尤其适合候选数量多但评估预算有限的生成式推荐/Query
  改写场景。

  - 对无前景候选提前拒绝、相近候选保留更多评估资源的原则，可直接迁移到推荐系统的多臂老虎机/贝叶斯优化选模流程中。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：自改进 Agent 的可靠评估常受评估噪声干扰，难以区分真实提升与随机波动。现有验证策略依赖固定接受标准或固定评估预算，但评估噪声因模型和 benchmark 差异很大；同一设置下不同候选所需评估任务数也可能相差悬殊。

**方法关键点**：Ruler-SI 是一个插件式验证框架，根据观测分数差和评估噪声自适应分配评估预算。它包含两个核心机制：一是对无前景候选早期拒绝；二是用学习到的 gate 在继续评估不太可能改变决策时停止比较，从而把更多预算留给接近的候选。整体可嵌入现有 optimizer 的验证流程。

**关键结果数字**：在 4 个 optimizers、4 个 benchmarks、2 个 backbone models 上，Ruler-SI 减少 35% 评估 tokens，同时测试集收益与原验证策略相当；在匹配预算下，比固定预算评估多保留 21 个百分点潜在性能收益，比先前统计检验方法至少高 31 个百分点。

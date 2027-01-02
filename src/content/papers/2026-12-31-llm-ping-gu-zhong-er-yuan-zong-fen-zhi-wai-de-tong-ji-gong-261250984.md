---
title: 'Before Declaring a Winner in LLM Evaluation: The Power Limits of Two Aggregate
  Scores'
title_zh: LLM 评估中二元总分之外的统计功效上限
authors:
- Hongwei Zhang
- Xixin Wu
- Helen Meng
affiliations:
- The Chinese University of Hong Kong
arxiv_id: '2612.50984'
url: https://arxiv.org/abs/2612.50984
pdf_url: https://arxiv.org/pdf/2612.50984
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: LLM 评估 · 统计功效
tags:
- LLM evaluation
- McNemar test
- statistical power
- paired testing
- benchmark sampling
- disagreement count
one_liner: 揭示仅用两个聚合分数进行 LLM 对比时统计功效的有限样本上界，并量化缺失 disagreement count 的代价
practical_value: '- 在模型对比（如 A/B 测试、离线 benchmark 评估）中，务必记录并报告成对 disagreement count（A-only、B-only），而不是只比较总体准确率或分数；这能显著提升判定真实胜者的统计功效。

  - 对于小样本评估，使用精确 McNemar 检验或单调成对检验（Mono），其功效远高于仅依赖两个总分的方法；在业务中可避免因样本量不足而错误宣称模型优劣。

  - 当评估成本高、只能使用子集时，优先选择能保留配对差异的采样策略；论文中的功效上界可作为设计实验时估计最小样本量的参考。

  - 在生成式推荐、Agent 任务评估等场景，模型输出往往是非确定性的，记录每一次对比的“谁赢谁输”比只记录平均指标更能支撑稳健的决策。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

**动机**：LLM 评估常用 benchmark 子集比较两个模型，仅报告两个聚合分数（如准确率）无法反映模型在具体任务上的分歧模式（disagreement count），这可能导致无法可靠判断全量 benchmark 的胜者，尤其当分数接近时。

**方法关键点**：论文针对预先指定的模型对，在无放回均匀采样 benchmark 子集的设定下，推导了仅使用两个成功总数、并控制双向 2.5% 假阳性率的任意检验的有限样本功效上界。同时引入单调成对检验（Mono），利用成对结果（A-only、B-only、both、neither）进行决策。在局部备择假设下，证明成对检验与双分数检验之间存在严格功效差距，且该差距可能随 benchmark 规模增大而持续。

**关键结果**：在三个公开评估档案中，精确 McNemar 检验的平均功效均超过双分数检验的功效上界。在 74 对非平局的 SWE-bench Verified 模型对上，若要在 160 个任务上达到 Mono 检验的平均功效，仅用两个总分至少需要 287 个任务。因此，论文建议每对模型的评估报告均应包含一个 disagreement count。

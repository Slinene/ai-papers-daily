---
title: 'MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution'
title_zh: MO-GEPA：反思式文本演化中的帕累托感知多目标搜索
authors:
- Shabnam Hassani
- Amin Nikanjam
- Soroosh Shahtalebi
affiliations:
- Huawei Canada
arxiv_id: '2612.41428'
url: https://arxiv.org/abs/2612.41428
pdf_url: https://arxiv.org/pdf/2612.41428
published: '2026-12-24'
collected: '2026-12-26'
category: LLM
direction: LLM Prompt 多目标优化
tags:
- prompt optimization
- multi-objective
- reflective evolution
- Pareto
- inference cost
- diversity
one_liner: 将反思式 prompt 演化扩展为多目标优化，通过 Pareto 感知选择与多样性存档获得紧凑的精度-成本权衡
practical_value: '- 在 LLM 驱动的推荐/Agent 流程中，不要把 prompt 搜索只做单目标精度优化；可仿照 MO-GEPA 同时优化质量指标（如点击率、相关性）与推理成本/延迟，产出
  Pareto 前沿供线上按预算/延迟要求路由或 A/B。

  - 多样性存档策略值得复用：从候选池前沿中按多样性抽出一个更小 prompt 集合，训练集超体积几乎不降（99.2%）且测试非支配率更高；可用于部署少量高质量
  prompt 变体，减少维护与评估成本。

  - 用反思式变异替代模板交叉/改写来生成候选 prompt：基于执行反馈诊断失败并变异，更容易找到针对业务 bad case 的有效写法；可结合线上日志/离线评估集迭代。

  - 选择前沿中高精度 prompt 能接近单目标 GEPA 精度，但推理成本降到 1/2.3–1/9.2；对成本敏感的电商搜索/推荐 LLM 应用尤其有直接参考价值。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

动机：LLM 对 prompt 设计高度敏感，单目标优化通常只关注任务精度，实际部署需要同时权衡精度与推理成本。现有 cost-aware 方法如 MO-CAPO 多依赖模板式交叉和改写，缺少执行反馈驱动的反思。

方法：MO-GEPA 扩展 GEPA 的 Pareto 优化能力，加入 Pareto-aware 候选选择与多样性感知 archive。候选变异通过自然语言反思，基于执行反馈诊断失败并提出新的 prompt mutation，从而发现并保留不同的 accuracy-cost 非支配解。在 3 个任务、2 个 open-weight 模型上与 MO-CAPO、NSGA-II-PO 对比。

关键结果：6 组 model-dataset setting 中，三种 MO-GEPA 变体在 5 组上取得更优 noisy R2 与 hypervolume。多样性 archive 比完整候选池前沿少保留 36% 的 prompt，平均保留 99.2% 的训练集超体积；其选出 prompt 在测试集上 18 次中有 12 次保持非支配，而 Pareto-based 变体仅 7 次。若从前沿选择训练精度最高的 prompt，精度与单目标 GEPA 差距在 0.03 以内，但推理成本降低 2.3–9.2 倍。

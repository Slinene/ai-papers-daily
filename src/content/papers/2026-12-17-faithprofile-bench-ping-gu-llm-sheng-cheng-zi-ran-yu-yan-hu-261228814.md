---
title: 'FaithProfile-Bench: Benchmarking Faithfulness in LLM-Generated Natural-Language
  User Profiles for Recommendation'
title_zh: FaithProfile-Bench：评估 LLM 生成自然语言用户画像忠实性的基准
authors:
- Xiao Chen
- Xiangmeng Wang
- Haitao Li
- Changyi Ma
- Hongzhi Yin
- Qing Li
affiliations:
- Hong Kong Polytechnic University
- LightSpeed
- CUHK-Shenzhen
- The University of Queensland
- Hong Kong Polytechnic University Shenzhen Research Institute
arxiv_id: '2612.28814'
url: https://arxiv.org/abs/2612.28814
pdf_url: https://arxiv.org/pdf/2612.28814
published: '2026-12-17'
collected: '2026-12-18'
category: RecSys
direction: 推荐系统 · 用户画像评估
tags:
- user profiling
- faithfulness
- benchmark
- temporal faithfulness
- counterfactual evaluation
- LLM
one_liner: 首个证据锚定的用户画像忠实性基准，区分静态与动态时间忠实性，并提出反事实时间忠实性评估器 CTF
practical_value: '- 评估 LLM 生成的用户画像时，不要只看下游推荐指标；引入 claim 级证据标注与五类错误 taxonomy（含静态错误和时间扭曲），可帮团队定位画像失真具体模式，提升信任度。

  - CTF 的反事实做法很轻量：对同一用户生成原历史与时间反转历史的画像，比较动态 claim 的行为顺序是否一致；可作为无监督/弱监督的自动化 temporal
  faithfulness 诊断器，适合接入推荐链路中的画像质量监控。

  - 构建面向推荐的画像或商品描述时，可要求模型输出可溯源到历史行为的 claim，并区分静态描述与动态演化；这能减少“合理但不忠实”的幻觉，便于后续审核与解释。

  - 该基准覆盖 10 个 LLM 和 3 个公开数据集，适合作为选型参考：不同 LLM 在画像忠实性上差异明显，尤其时间错误普遍，迁移评估器表现差，提示我们不能直接沿用通用忠实性评估工具。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：LLM 推荐系统中自然语言用户画像被广泛使用，但其质量通常只通过下游效用间接判断，缺少对画像 claim 是否被历史行为支持、是否准确刻画兴趣演化的验证。

方法关键点：构建 FaithProfile-Bench，包含 1021 个画像，来自 10 个 LLM 在 3 个公开推荐数据集上的生成，提供 claim 级证据标注、画像级二值标签，以及覆盖静态错误和时间扭曲的五类 taxonomy。基准区分静态描述忠实性与动态时间忠实性，支持细粒度诊断。实验表明代表性忠实性评估器迁移到该场景效果差，尤其检测时间错误。为此提出 Counterfactual Temporal Faithfulness (CTF)：分别用原始历史和反转时间顺序的历史生成画像，比较动态 claim 的行为顺序是否在干预下一致变化，从而诊断时间忠实性。

关键结果：现有评估器在时间错误检测上表现不佳，CTF 能有效充当时间忠实性诊断器；数据和代码开源。

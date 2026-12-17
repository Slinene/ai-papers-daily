---
title: 'Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels'
title_zh: 预测驱动的语料挖掘：稀缺标签下覆盖率有效的统计估计
authors:
- Jing Wang
- Jie Shen
- Amar Sra
- Yiming Luo
- Qiaomin Xie
- Jeremy C. Weiss
affiliations:
- National Library of Medicine
- Stevens Institute of Technology
- Aurora St. Luke’s Medical Center
- Columbia University
- University of Wisconsin–Madison
arxiv_id: '2612.27149'
url: https://arxiv.org/abs/2612.27149
pdf_url: https://arxiv.org/pdf/2612.27149
published: '2026-12-16'
collected: '2026-12-17'
category: Other
direction: 预测驱动推断 · LLM 弱监督
tags:
- prediction-powered inference
- LLM annotation
- weak supervision
- calibration
- prevalence estimation
- uncertainty quantification
one_liner: 用LLM伪标签加预测驱动推断校正偏差，仅需少量专家标签估计语料比例并给出有效置信区间
practical_value: '- 业务中若用 LLM 做弱标注/打分来估计比例指标（如差评率、类目占比、意图分布），不要直接聚合 LLM 标签；可用 PPI
  思路，只需约 100 条随机/代表性人工标注即可校正系统性偏差，得到覆盖有效的置信区间。

  - 工程实现要做 out-of-sample calibration 和 cross-fitting：LLM 标定/概率校准所用的数据不能与 PPI 估计数据重叠，否则会因校准泄漏导致覆盖率严重下降；建议把数据切分成
  disjoint sets。

  - 人工校准样本必须具有代表性，不能只挑高置信或易标注样本，否则 PPI 校正失效；在电商/推荐场景建议按流量、类目或时间做分层随机采样。

  - 相比 Adjusted Classify-and-Count，PPI 在覆盖率相当下区间可窄 2.5–3 倍；在需要更紧指标置信区间时优先选 PPI，而不是仅依赖
  ACC 或 naive pseudo-label counting。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

动机：医学病例报告等自由文本是稀缺疾病、药物副作用追踪的关键语料，但人工标注成本过高，LLM 可大规模标注却会引入系统性分类偏差，导致计数/比例估计不可靠。

方法关键点：
- 将 LLM 标注视为有偏伪标签，采用 prediction-powered inference（PPI）结合小规模专家标注（约 100 份报告）校正偏差。
- 使用 out-of-sample calibrated LLM pseudo-labels，并通过 cross-fitting 防止校准泄漏。
- 依赖专家样本的 representativeness 假设，输出语料级比例估计和附带覆盖率保证的置信区间。

关键结果：在两个 truth-known 生物医学 benchmark 上，名义 95% PPI 区间的经验覆盖率为 0.91–0.96，平均比纯专家标注区间窄 15–21%；Adjusted Classify-and-Count 覆盖相当但区间宽 2.5–3 倍；naive pseudo-label counting 在系统偏差下覆盖率为 0；压力测试验证了 cross-fitting 与代表性专家采样的必要性。

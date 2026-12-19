---
title: 'Curse of Corpus: Do Models Reason Beyond Counting and Composition?'
title_zh: 语料库诅咒：模型推理能超越计数与组合吗？
authors:
- Subrata Ashe
- Thomas Rochman
- Naren Nallapareddy
- Adhithya Ravichandran
affiliations:
- Meta
arxiv_id: '2612.29403'
url: https://arxiv.org/abs/2612.29403
pdf_url: https://arxiv.org/pdf/2612.29403
published: '2026-12-17'
collected: '2026-12-19'
category: Eval
direction: PRM 评估 · 第一错误指标 Ahazard
tags:
- Process Reward Model
- AUROC
- Shortcut Learning
- Evaluation
- Reasoning
one_liner: 揭示 PRM 评估中 AUROC 被位置与语料捷径支配，提出 Ahazard 第一错误指标消除捷径
practical_value: '- 在构建步骤级质量分或过程奖励模型时，避免直接使用 absorbing label 下的 AUROC 作为选择依据；该指标会奖励“位置越靠后越可能错”或“知道来自哪个业务场景”的捷径模型。建议采用同语料、同位置、同长度的配对比较或
  Ahazard 式 first-error 指标。

  - 对多业务线混合的 LLM 评估数据，pooled AUROC 可能被语料先验主导；应分层评估并检查跨域 pair 占比，避免选择只会识别域标签的 verifier。

  - 在电商/Agent 多轮对话或导购推理轨迹中，可借鉴 first-error 思想：只保留轨迹中的首次错误，并与相同轮次、相同长度的正确轨迹比较，降低长度和轮次偏差。

  - 做 best-of-N 选择或 RLHF 时，最终用业务指标（转化、点击、成交）校准，避免中间指标与线上不一致；论文中 headline 与最终答案测试一致性远高于
  pooled AUROC。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**：过程奖励模型（PRM）评估常用 step-level AUROC，但 absorbing-label 会把首个错误之后的步骤也标为错误，导致仅靠步骤位置就能获得高 AUROC；pooled 多语料 AUROC 还会奖励识别语料来源的 scorer。

**方法关键点**：将 AUROC 拆解为步骤对比较，量化位置与语料捷径；提出 Ahazard 第一错误指标，每个解只保留到第一个错误，并与同语料、同位置、同长度的正确步骤比较，使任何仅依赖 corpus/position/length 的 scorer 得 0.5。

**关键结果**：在 held-out set 的 absorbing labels 下，93.84% 的 pair 跨语料，仅知道 corpus 的 scorer 达 pooled AUROC 0.9228，超过 fine-tuned 31B verifier 的 0.9151；position-only score 在 absorbing labels 下最高提升 0.3124。Ahazard 下两个 trained verifier 得 0.7723 和 0.7304；在 best-of-8 最终答案测试的 19 对 scorer 中，Ahazard 与测试一致 18 对，pooled AUROC 最多一致 13 对；AUROC 在 native labels 下平均一致 19 对，但在 absorbing labels 下可低至 11 对。

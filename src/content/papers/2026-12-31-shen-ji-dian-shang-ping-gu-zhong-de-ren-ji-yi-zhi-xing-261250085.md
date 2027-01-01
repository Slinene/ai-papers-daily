---
title: Auditing Human-AI Agreement in E-Commerce Evaluation
title_zh: 审计电商评估中的人机一致性
authors:
- Chang Xu
- Eunsun Kim
arxiv_id: '2612.50085'
url: https://arxiv.org/abs/2612.50085
pdf_url: https://arxiv.org/pdf/2612.50085
published: '2026-12-31'
collected: '2027-01-01'
category: Eval
direction: LLM 评估一致性审计
tags:
- Fleiss' kappa
- Human-AI agreement
- LLM evaluation
- E-commerce search
- Relevance labeling
one_liner: 揭示 pooled Fleiss' kappa 会掩盖模型与人类逐条一致性差异，主张报告配对 match rate
practical_value: '- 用 LLM 做搜索相关性/意图分类标注时，别只看「模型加入人工 panel 后的 pooled kappa」；必须同批 item
  上报 model-human 与 human-human 的 pairwise match rate，否则一致性可能被高估。

  - 与多数票比较会高估模型：模型只需学到多数模式，却未必达到任意两名标注员的一致性。应把 human-human individual agreement 作为
  upper baseline，model-human individual agreement 作为核心指标，多数票仅作辅助。

  - 如果已有 benchmark 只发布 kappa 和人工标签频率，可基于「每 item 固定 5 人 + 1 模型」的 panel 结构反推 model-human
  一致率上下界，快速 audit 是否值得引入该模型。

  - 生产评测中同时统计 label frequency，防止模型与人在类别分布上存在系统性偏差；一致率与频率一起上报，便于定位是整体判断差异还是少数类别偏差。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：LLM 已用于电商产品搜索相关性判断和账单分类等标注任务，但现有评估常把人与模型评分合并计算一个 agreement，或只与人类多数票比较，无法回答「模型与单个标注员的一致性是否不低于两名人类标注员之间的一致性」。

**方法关键点**：论文区分三类一致性：模型与单个标注员、模型与多数票、以及把模型加入原人工 panel 后的 pooled Fleiss' kappa。通过构造示例说明，在原有人工 panel 不变、仅给每条记录增加一个模型评分时，pooled kappa 可能保持不变，而模型直接 match rate 可能高于或低于人类相互一致率。对 billing benchmark，利用已发表的 kappa 和发布的人工标签频率，在「5 名原人工评分 + 1 个模型评分」的 common-panel 假设下，给出模型-人类直接一致率的上下界。对 product-search 研究，重新比较模型配置与固定的人类-人类 baseline：部分配置相对多数票超过 baseline，但相对 individual ratings 未能超过。

**结果**：pooled kappa 对逐条一致率不敏感；与多数票比较会高估模型表现。应报告同批 item 上的 model-human 与 human-human match rate，并同时给出模型与人工标签频率。

---
title: 'CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation'
title_zh: 内容锚定的选择性记忆检索用于长序列推荐
authors:
- Pinbo Wang
- Zhijie Lai
- Yimei Zhang
- Ruiji Xu
- Linan Zhu
- Zhi Liu
- Guojiang Shen
- Xiangjie Kong
- Xiao Han
affiliations:
- Zhejiang University of Technology
- Zhejiang Key Laboratory of Visual Information Intelligent Processing
arxiv_id: '2612.48366'
url: https://arxiv.org/abs/2612.48366
pdf_url: https://arxiv.org/pdf/2612.48366
published: '2026-12-30'
collected: '2026-12-31'
category: RecSys
direction: 长序列推荐 · 选择性记忆检索
tags:
- Long-sequence Recommendation
- Selective Memory Retrieval
- Content Anchoring
- Readout Budget
- Sequential Recommendation
- Catalog Transfer
one_liner: 在有限读取预算下，用离线冻结的内容键做锚定检索，使长序列推荐在新目录上可迁移且增益可归因
practical_value: '- 长历史用户建模可显式设置 readout budget B，把“读哪些历史”做成选择性检索而不是全量注意力，线上推理成本可控；用
  controlled comparison 分离“选择策略”和“读取器”带来的收益，便于 AB 归因。

  - 用离线从交互数据构建的 content key 锚定检索，不要只依赖 item ID embedding；当商品/内容 catalog 更换、新 item
  冷启动时，只需重建离线 key，线上模型无需重训，适合电商频繁上新。

  - 内容锚定比 learned identifier keys 更稳，可以复用商品文本、类目、图像等多模态 embedding 作为冻结 key，降低缓存更新复杂度，同时保留语义泛化。

  - 若召回/排序链路有读取候选历史的需求，可参考 CMR 的固定预算 top-K 比较机制，把长序列压缩为少量关键交互，减少 KV/特征存储，适合 Agent
  记忆检索等场景。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：长交互历史存储便宜但读取昂贵，用户记录可能有数千条，大多数与下一次点击无关；且 item ID 与 catalog 绑定，规则难以迁移到新 catalog。现有方法不能在有限读取预算下同时做到增益可归因和 catalog 迁移。

方法关键点：提出 CMR，将 readout 组织为固定预算 B 下的 controlled comparison；选择性读取器从长历史中选出最多 B 条关键交互，内容键冻结并离线从交互数据构建。比较 vanilla read、selective read、content anchor 等设置，可归因读取或选择带来的增益；冻结内容键让 catalog 变化时只需重建离线 keys，而内容锚定使检索在 learned identifier keys 退化时更稳定。

关键结果：在 Amazon Books 和 Yelp18 两个数据集上，CMR 超过所有 baseline；代码已开源。

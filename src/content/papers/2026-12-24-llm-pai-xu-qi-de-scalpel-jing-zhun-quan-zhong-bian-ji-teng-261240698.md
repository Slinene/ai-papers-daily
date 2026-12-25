---
title: 'The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao
  Search'
title_zh: LLM 排序器的 Scalpel 精准权重编辑：腾讯元宝搜索垂直适配
authors:
- Ganglin Bao
- Dezhi Ye
- Jiahao Cao
- Aiting Liu
- Chao Deng
- Jie Liu
- Haijin Liang
- Haibo Shi
- Jin Ma
affiliations:
- Yuanbao Team, Tencent
arxiv_id: '2612.40698'
url: https://arxiv.org/abs/2612.40698
pdf_url: https://arxiv.org/pdf/2612.40698
published: '2026-12-24'
collected: '2026-12-25'
category: RecSys
direction: LLM 排序器权重编辑垂直适配
tags:
- LLM Ranker
- Weight Editing
- Vertical Adaptation
- Learning to Rank
- Efficient Fine-tuning
one_liner: 直接编辑少量排序器权重，在垂直域提升 PNR 且通用查询几乎不受损
practical_value: '- 多品类/多场景共享排序模型可用“目标 margin + 参考重放保护”的最小二乘编辑替代全量微调，仅改动 0.1% 级参数，算力降约
  87%，适合类目化频繁更新。

  - 把通用流量保护实现为 query 内中心化的参考分数二次惩罚，避免显式构造所有 pair，可直接复用到推荐/搜索模型的定向更新损失。

  - 上线前设置 replay panel 保留阈值（如通用 PNR ≥ 99.5% base）作为自动门禁，过滤目标集上涨但通用回退的候选模型，比单看目标域指标更贴近生产安全。

  - 建议从 scoring head 入手做定向编辑：线性响应精确、权重少、风险低；若需输入条件化修正，可再替换 FFN 单元或加低秩 attention value
  update，但必须导出后评估完整排序。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
腾讯元宝搜索用一个共享 LLM ranker 同时服务通用查询和金融/医疗/法律等垂直查询。全量微调适配某一垂直容易损害通用排序；为每个垂直维护独立模型又会引入路由和成本。需要一种后训练方法，只更新少量权重、保持推理打分路径不变，显式指定哪些分数差要修复、哪些要保留。

## 方法关键点
- 评分路径：冻结 backbone 时，latent score z = wᵀh 对 scoring head 权重是线性的；最终 satisfaction score 经五个固定 cutpoints 的 sigmoid 映射。
- 目标函数：正则化最小二乘，平衡三部分：Fθ−b 修复目标垂直的 pair gaps；μ‖Pθ−u‖² 保留参考查询的 centered relative scores（query 内中心化，惩罚所有 pairwise gap 变化而不显式枚举）；λ‖θ‖² 限制更新量。
- Vertical 1 编辑三处：scoring head（2048 权重）、最后 transformer block 中 8 个低贡献 FFN 单元（用 metadata probes 重写 gate rows）、attention value projection 的低秩更新（rank≤32，类似 LoRA，因子由 score sensitivities 固定）。三个 fit 的 head correction 取平均，导出 BF16 后评估完整 ranker。
- Vertical 2 只编辑 scoring head 的 2048 个权重，并通过四个 replay panels 要求保留至少 99.5% base PNR 的开发选择门禁。

## 关键实验
Vertical 1：Direct Edit 改变 1.32B 参数中 0.158% 存储值；Vertical 1 Random PNR 从 3.3069 升至 3.4690（+4.90%，95% CI 不含零），General Random PNR 从 4.3980 降至 4.3820（-0.36%，CI 含零），优于 Full FT 和 Masked FT。GPU 1.90 小时 vs 历史全量微调 15.23 小时，降 87.5%。Vertical 2：Direct Head Edit primary PNR +0.0449（2.7729→2.8178），General Random +0.19%；在线 A/B 专家 GSB +14.4%，bad-case rate −18.2%。

最值得记住：共享 ranker 的垂直适配可以通过编辑少量权重实现，关键是同时优化目标 margin 和参考 query 相对分数保留。

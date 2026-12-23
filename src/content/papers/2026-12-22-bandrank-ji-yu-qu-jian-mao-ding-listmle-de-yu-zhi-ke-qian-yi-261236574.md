---
title: 'BandRank: Interval-Anchored ListMLE for Threshold-Transferable Pointwise Reranking'
title_zh: BandRank：基于区间锚定 ListMLE 的阈值可迁移点态重排
authors:
- Yixin Qin
- Shi-Zhe Chen
- Zhiqi Yu
- Siyuan Cheng
- Jinwen Luo
- Zheng Wei
affiliations:
- Tencent PCG
- The University of Hong Kong
- Tencent CSIG
arxiv_id: '2612.36574'
url: https://arxiv.org/abs/2612.36574
pdf_url: https://arxiv.org/pdf/2612.36574
published: '2026-12-22'
collected: '2026-12-23'
category: RecSys
direction: 点态重排训练目标 · 跨查询分数校准
tags:
- ListMLE
- threshold calibration
- pointwise reranking
- cross-query consistency
- LoRA
- multi-modal retrieval
one_liner: 用 query 共享的分数区间锚定 ListMLE，使点态重排器具备跨查询一致的绝对分数与阈值迁移能力
practical_value: '- 若线上需要全局固定阈值过滤低质候选（如广告/商品相关性门槛），可直接借鉴 BandRank 的区间锚定：给每个相关性等级设定共享的
  sigmoid 分数区间（如 [0,0.4,0.6,0.8,1]），在 logit 空间加 softplus 惩罚，与 ListMLE 或 pairwise 目标联合训练，低成本获得跨
  query 分数可比性。

  - 用 transferred balanced accuracy (tr. BA) 替代只看 nDCG/AUC 来评估跨 query 阈值稳定性；尤其在确定固定截断阈值上线前，该指标能提前发现分数漂移风险，避免线上误过滤。

  - 训练数据构造采用“粗粒度分级 + 细粒度组内排序”两阶段 LLM 标注，可迁移到电商多级相关性数据生成；用多排列取 LCS 聚合排序可有效降低标注位置偏差。

  - 区间锚定边界可配置，调整 band layout 即可改变运营阈值位置，无需重新训练模型，适合快速适配不同业务容忍度；LoRA 微调成本低，便于快速实验。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
点态神经重排器因 O(N) 推理高效而被广泛部署，但训练目标存在两难：硬点态目标压缩分级区分度，忽略相近等级差异；ListMLE 等 listwise 目标具有平移不变性，无法确定分数原点，导致跨查询分数漂移，全局固定阈值失效。需要同时保证 within-query 判别力和 cross-query 分数一致性。

## 方法关键点
- **训练数据构建**：两阶段 VLM 标注。先用 Qwen3.6-27B 对 top-100 候选做粗粒度 4 级分级（Exact Match / High Visual Deception / Weakly Related / Irrelevant），再对每级内部做细粒度排序，5 种输入排列取最长公共子序列（LCS）作为 golden order。
- **BandRank 目标**：`L = λListMLE LListMLE + λAnchor LAnchor`。ListMLE 学习候选相对排序；锚定损失在 logit 空间对每个等级施加区间 softplus 双边界惩罚，区间边界设为 [0,0.4,0.6,0.8,1]（对应 sigmoid 分数），外侧等级仅单边约束，梯度有界，避免个别噪声样本造成过大影响。
- **训练与推理**：Qwen3-VL-8B / Qwen3-8B 用 LoRA 微调，每个 query 1 个正样本 + 7 个负样本，λListMLE = λAnchor = 1，β=1。推理仍是单候选独立打分，保持 O(N) 并行效率。

## 关键实验与结果
- MultiVENT 2.0 视频基准：nDCG@5 65.3（较之前 SOTA 提升 7.6 点），Recall@5 53.8（提升 5.1 点）。
- 跨查询阈值迁移：下边界（G2 vs G0） judged negatives tr. BA 70.4% vs BCE 68.3%（+2.1），unjudged full pool 85.6% vs 79.5%（+6.1）。
- 跨模态泛化：MMDocIR tr. BA 最高，TREC DL nDCG@10 平均 72.6（超过 Qwen3-Reranker-8B 70.7）。
- 消融：单独 ListMLE 提升排序但分数漂移，单独锚定提供尺度但排序弱，二者结合同时提升；点锚定与 ListMLE 不兼容，区间锚定因更强恢复力而占优。

**最值得记住的一句话**：ListMLE 决定序，区间锚定定原点，点态排序器也能拥有跨查询可信的绝对分数。

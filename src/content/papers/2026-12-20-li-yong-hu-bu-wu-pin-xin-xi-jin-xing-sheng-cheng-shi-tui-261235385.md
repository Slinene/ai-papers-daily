---
title: Exploiting Complementary Item Information for Generative Recommendation
title_zh: 利用互补物品信息进行生成式推荐
authors:
- Zhongjin Zhang
- Cong Fu
- Jiazhi Xia
affiliations:
- Central South University
- Independent Researcher
arxiv_id: '2612.35385'
url: https://arxiv.org/abs/2612.35385
pdf_url: https://arxiv.org/pdf/2612.35385
published: '2026-12-20'
collected: '2026-12-23'
category: GenRec
direction: 生成式推荐 · 多语义ID视图与重排融合
tags:
- Semantic ID
- Generative Recommendation
- Multi-view Learning
- Dense Refinement
- Re-ranking
- Training Strategy
one_liner: 多视图Semantic ID与稠密表示互补建模，Learn-Before-Fuse训练策略提升生成式推荐
practical_value: '- 电商生成式推荐可并行构建行为 SID、语义 SID、商品图谱 SID，独立量化保留不同关系；训练时用交替 temporal/view
  attention 交互，但保留各 view 独立解码器与候选并集，避免强行统一 SID 导致关系冲突。

  - Learn-Before-Fuse 可迁移到多信号/多特征融合：先只训练难以直接利用的弱通路（如新召回特征、SID predictor），建立后再加入强信号（如
  dense embedding、已有 decoder evidence），防止模型贪心拟合强特征。

  - 重排阶段将 beam search 概率、rank、跨 view 支持等生成证据作为特征，与直接 user-item relevance 拼接后 listwise
  排序，能有效恢复仅被少数 view 命中的相关候选；适合电商召回后粗排/精排。

  - 上线前可用 shuffle/zero-out 诊断各输入通路贡献；若发现模型对某一路径过度敏感，可通过训练顺序或残差注入方式平衡，而不是简单 early fusion。'
score: 9
source: huggingface-daily
depth: full_pdf
---

**动机**：Semantic ID (SID) 把物品压缩成离散 token，让生成式推荐直接预测下一个 item。但单一 SID 空间难以同时表达行为互补、语义相似、图结构等多面关系，量化还会丢失连续表示中的细粒度信息。多 SID view 与 dense 表示能补充信息，但联合训练时模型倾向于先拟合易优化信号，未必真正利用互补信息。

**方法关键点**：
- 多 SID view：用 FAMAE 行为表示、Sentence-T5 文本表示、Node2Vec 图表示分别经 GAOQ 独立量化，构建独立 codebook 与预测空间；各 view 的 SID 不必共享 token 语义。
- ITV Encoder：按 item 历史×SID slot×view 组织输入，交替做 temporal attention（view 内序列建模）和 view attention（跨 view 信息交换），保留 view-specific decoder 独立 beam search，候选取并集。
- Dense residual refinement：将 dense item 表示经过 slot-specific 投影后加到离散 SID embedding 上，共享于所有 view，补充量化丢失的连续信息。
- History-aware re-ranking：用连续表示对 user history 和 candidate item 直接建模 item-level relevance；同时将 view-specific 生成概率、beam rank、跨 view 支持等编码为 generation evidence，拼接后 listwise 排序。
- Learn-Before-Fuse (LBF)：生成阶段先只训练多 SID predictor，建立后再引入 dense refinement；重排阶段先只学 history-conditioned item relevance，再引入 SID decoder evidence。

**关键实验**：
- 10 个 Amazon Reviews 2023 数据集，对比 HGN、SASRec、BERT4Rec、S3-Rec 以及 TIGER、LETTER、EAGER、ETEGRec、LIGER、ReSID。
- 相比最强 baseline ReSID，CVGR2-SUM 平均 R@10 提升 9.95%，完整 CVGR2 平均 R@10 提升 23.06%，在 8/10 数据集上最优。
- 多 view 互补：Independent Generators 合并三 view 后超过所有单 view；ITV 在 BP/BPC 取得最高聚合 R@10（4.6496 / 3.8294），并保留更多单 view 独有命中。
- Dense refinement：Graph dense + LBF 比 SID-only 在全部 10 个数据集四 seed 平均有提升；LBF 优于 Early Fusion，并且模型对 SID 和 dense 输入都保持敏感，而非被 dense 主导。
- Re-ranking：LBF 融合比 Joint Fusion 在 BP/BPC 分别 +7.07% / +1.02%；81.5% 的额外 Top-10 命中来自仅 1-2 个 SID view 命中的稀疏支持样本。

**最值得记住的一句话**：更丰富 item 信息能否转化为推荐提升，关键不仅在建模方式，也在训练顺序——先建立难学但互补的预测通路，再加入易利用信号做细化。

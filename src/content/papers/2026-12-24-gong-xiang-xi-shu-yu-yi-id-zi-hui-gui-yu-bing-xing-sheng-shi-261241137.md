---
title: Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation
title_zh: 共享稀疏语义ID：自回归与并行生成式推荐
authors:
- Fengshi Zhang
- Cong Xu
- Xiyan Ding
- Wei Zhang
affiliations:
- East China Normal University
- Anhui Normal University
arxiv_id: '2612.41137'
url: https://arxiv.org/abs/2612.41137
pdf_url: https://arxiv.org/pdf/2612.41137
published: '2026-12-24'
collected: '2026-12-25'
category: GenRec
direction: 生成式推荐 · Semantic ID 稀疏编码
tags:
- Semantic ID
- Generative Recommendation
- Sparse Coding
- Item Tokenization
- Autoregressive
- Parallel Decoding
one_liner: 共享词典+Lasso联合选原子，再按前缀负载重排token，提升生成式推荐NDCG@10
practical_value: '- 若在建 Semantic ID 生成式召回，可将 item 内容 embedding 用 spherical K-means
  训练共享 dictionary，再用 Lasso 离线选 top-3 atom 作为 ID；共享 codebook 使 token 跨位置同义，利于长尾 item
  复用热门 token 与跨位置迁移。

  - 排序优化很便宜：固定首 token，仅在后两位系数相近时按 prefix 训练频次负载做贪心 swap，离线耗时占 tokenization <1%。可直接用于现有
  SID/层级类目，降低 AR beam search 的 prefix 碰撞。

  - 如果线上 latency 敏感，可把同一套 SID 直接给并行生成头（RPG 式），不增加 token budget，但需注意 token 顺序会影响 prediction
  head 分配；该工作显示并行下也有稳定 NDCG 收益。

  - 属性冗余可通过 Top-1/Top-2 覆盖与 redundancy 指标监控；若长尾效果差，优先检查 token 是否跨位置共享、后位是否补充新属性。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
Semantic ID 用少量 token 表示 item，token budget 有限。RQ 每层独立 codebook 带来两个问题：同一 item 多个 token 重复描述同一属性；同一 index 在不同位置语义不同，跨位置 token 复用受限，影响相关 item 泛化与长尾共享。

**方法关键点**
- 共享 dictionary：对 frozen Sentence-T5-XL item embedding 做 spherical K-means，得到 768 个单位原子；所有位置共用同一 codebook。
- LARS tokenizer：用 Lasso 联合估计 item embedding 在 dictionary 上的稀疏系数，取 |coef| top-3 作为 SID。联合选择减少冗余属性，shared codebook 让同 index 跨位置同义。
- NTB 排序：保持 first token 固定，仅当后两个系数接近（ρ=0.8）且 swap 降低 prefix 负载平方和 C2 时交换；负载权重为 1+训练出现频次。排序不影响重建，但改变 beam search 的 prefix 分布。
- 兼容 AR/PAR：TIGER 加 suffix；RPG 三个 parallel head 预测同一 SID。

**关键结果**
- Beauty/Toys/MicroLens50K 上，TIGER 中 LARS-NTB 比最强外部 baseline NDCG@10 提升 5.08%–7.91%；三数据集均最高。
- RPG 并行生成同样最优，Beauty 上 NDCG@10 相对最强外部 +22.08%。
- Beauty 上 Top-2 属性冗余从 RQ-VAE-STE 45.29% 降至 31.46%；LARS-NTB Top-2 coverage 77.54%。
- 长尾案例：稀有 derma roller 与热门 item 共享更多 token。

**最值得记住**
把 SID 的“选哪些原子”和“按什么顺序排”拆开，用共享词典+Lasso 联合选择，再按前缀负载做局部交换，能在不增加 token budget 的前提下同时提升自回归和并行生成式推荐。

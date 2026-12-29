---
title: 'DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs,
  and Serving Physics in Generative Recommendation'
title_zh: DriftSID-Bench：生成式推荐中语义ID码本漂移、头冷权衡与服务物理测量
authors:
- Rishabh Misra
arxiv_id: '2612.42339'
url: https://arxiv.org/abs/2612.42339
pdf_url: https://arxiv.org/pdf/2612.42339
published: '2026-12-25'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · Semantic ID 漂移基准
tags:
- Semantic ID
- Generative Retrieval
- Codebook Drift
- Cold-start
- Benchmark
- MTP
one_liner: 严格因果基准揭示生成式推荐码本漂移和冷启动难题，连续检索与SRQ-VAE更稳
practical_value: '- **冷启动先上连续语义检索**：Day-0 冷启动场景，Dense-SASRec 的 dot-product 连续检索比离散
  Semantic ID 的 Recall@10 高 1.9–6.7×，因为离散 trie 叶子碰撞会把冷物品埋在暖物品后面。电商新品冷启动建议先用连续 embedding
  检索做兜底，离散 SID 仅用于头部重复推荐。

  - **码本冻结与漂移监控**：生产环境 tokenizer 一旦冻结，不能用未来数据重训，否则历史 tuple 突变 >99%，冻结模型精度暴跌 34–92%。应建立时间窗口分界的码本漂移监控，优先采用
  scale-aware orthogonal SRQ-VAE，其 residual coupling 比 RQ-VAE 低 1.9–6.7×，冻结后碰撞率最稳定。

  - **码本更新要联合模型刷新或锚定**：若必须 refit codebook，不要只 refit tokenizer 而保持推荐模型冻结；应在冻结码本上 retrain
  推荐权重，可恢复全联合 re-index 的 96–97%。对 collaborative SID 类混合方案，全联合刷新收益更大。

  - **并行 MTP-Rank 替代 Trie Beam Search**：单 query 的 GPU P99 延迟可降 1.3–2.3×，同时冷启动 Recall
  在离散 SID 中最好。工业部署可优先考虑单次并行 multi-token prediction + joint listwise ranking loss，避免多步
  beam search 的延迟和冷启动劣势。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
生成式推荐用 compact 的 L-token Semantic IDs 替代百万级 item embedding 表，但公开基准普遍在 split 前用全量多年度 catalog 训练 RQ-VAE tokenizer，造成未来 item 分布泄漏并掩盖 longitudinal codebook drift。生产环境中 tokenizer 在 T4 冻结后，新窗口 item 无法改动历史 token ID，否则触发全量 re-index 和下游模型重训。

**方法关键点**
- 构建 DriftSID-Bench：三个 permissive 许可领域（fashion RentTheRunway、media IMDb、knowledge OpenAlex AI），12 个 timestamp-atomic 时间窗口，严格 T1–T4 训练、T5–T12 评估，57.3% item 在 T4 后到达，包含 83,304 个 Day-0 冷启动事件。
- 评估 4 种 tokenizer：RQ-KMeans、Euclidean RQ-VAE、SRQ-VAE（scale-aware orthogonal）、Hybrid Collab-SID；均采用 384 维 BGE 文本 embedding 和因果预标准化。
- 评估 6 种 2 层 causal Transformer 推荐模型：SASRec、Dense-SASRec、TIGER-RQ、SIGER-SRQ、MTP-Rank、Hybrid-CollabSID，覆盖离散 SID、连续检索、并行 multi-token prediction。
- 分层指标：head repeat、recent warm、day0 cold，以及 T8 codebook refit 后的 vocabulary mutation 与 serving latency。

**关键结果**
- SRQ-VAE 将 inter-level residual coupling |cos(el, r_{l+1})| 降低 1.9–6.7×，并在三个领域均取得最低的冻结后 OOD 碰撞率。
- Dense-SASRec 在 Day-0 冷启动 Recall@10 上比离散 SID 高 1.9–6.7×；离散 SID 则在 Head-Repeat NDCG 上领先，如 fashion 上 TIGER-RQ 3.06 vs Dense 1.44，knowledge 上 SIGER-SRQ 4.31 vs Dense 3.86。
- MTP-Rank 的单 query GPU P99 decode latency 比 3-step Trie Beam Search 降低 1.3–2.3×，且离散 SID 模型在 Day-0 recall 上最优。
- T8 重训 tokenizer 使 >99% 历史 tuple 突变，冻结模型精度下降 34–92%；在冻结 SRQ-VAE 码本上 retrain 推荐权重可恢复全联合 re-index 的 96–97%。

**最值得记住的一句话**：连续语义检索是生成式推荐冷启动的强 baseline，码本漂移必须用严格因果基准评估，且码本更新需联合模型刷新或保持码本锚定。

---
title: 'DualSpec: Joint Spectral Inversion and Distillation for LLM-enhanced Sequential
  Recommendation'
title_zh: DualSpec：联合谱反演与蒸馏的 LLM 增强序列推荐
authors:
- Zesheng Li
- Yudian Wang
- Chengchang Pan
- Honggang Qi
affiliations:
- University of Chinese Academy of Sciences
arxiv_id: '2612.34193'
url: https://arxiv.org/abs/2612.34193
pdf_url: https://arxiv.org/pdf/2612.34193
published: '2026-12-21'
collected: '2026-12-22'
category: RecSys
direction: LLM增强序列推荐 · 谱压缩与蒸馏
tags:
- Sequential Recommendation
- LLM Embedding
- Knowledge Distillation
- Spectral Compression
- Long-tail Recommendation
one_liner: 在压缩 LLM 文本嵌入前学习有向物品关系并蒸馏到紧凑模型，显著提升长尾推荐
practical_value: '- 长尾商品初始化：不要只对完整 LLM 文本嵌入做 PCA/SVD 压缩。可以先离线用完整嵌入 + 交互序列学 EASE/SLIM
  式有向 item-item 转移矩阵，再取其 top-k 邻居对文本 embedding 做 successor feature propagation，最后压缩成小维
  ID 表；这能保留型号、兼容性等低频但关键的语义差异。

  - 冷门 item 上下文：训练时按 interaction count^{-1/2} 采样合成短历史，让冷门商品作为 source 出现，而不是只作为 target；可用
  teacher 的 top-b 邻居构造合成 pair，稳定提升尾部曝光和覆盖率。

  - 在线融合与复购：线性 teacher 可只存稀疏 top-B 邻接表，B=32 时仅 2.2MB 且保留 98.8% NDCG@10，适合作为召回或重排附加分。但复购/回头客场景要单独建模
  seen-item gate，或让 teacher fusion 权重随用户历史自适应，否则 teacher 的 additive 打分容易拉低 repeat
  target 排序。

  - 工程实现：teacher 求解用 Woodbury + PCG 流式 block，避免显式 I×I 稠密矩阵；10 万 item、100 万 prefix
  单次拟合约 198s / 7.3GB GPU，可直接迁移到商品目录构建离线 item graph 特征。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
序列推荐常把 3072 维 LLM 文本嵌入压到 128 维，但仅靠文本谱压缩会在观察用户行为前就决定保留哪些语义方向。像电池型号这类低方差但决定购买的长尾特征，一旦被 SVD 截断，稀疏交互很难再恢复。

**方法关键点**
- 先学后压：DualSpec-T 线性 teacher 在完整文本空间联合求解有向 next-item 预测与文本重建（EASE 式自重建 + 语义重建 + ridge），零对角避开自转移；用 Woodbury+PCG 流式求逆，保留每行 top-B 稀疏邻居。
- 行为引导压缩：用 teacher 邻居把后继商品文本特征传播到源商品，再对完整文本做 spectral map 得到 anchor，冻结后学残差。
- 蒸馏：对真实历史做 K-fold out-of-fold soft top-k ranking distillation；按 interaction count^{-1/2} 采样冷门源商品生成合成短历史，补充冷启动上下文。
- 部署：Lite 仅用学生模型；Full 用标准化后学生分与稀疏 teacher 分加权，另设 seen-item gate 处理复购。

**关键结果**
在 Beauty、Toys、Sports 上，DualSpec 相对最强 baseline 的 NDCG@10 提升 71.6%–89.5%，Lite 保留 84%–91% 收益；Beauty 长尾 NDCG@10 由 ACE 的 0.0177 升至 0.0562，尾部曝光 28.4%→48.7%。直接谱截断证据：仅给 teacher 前 128 个主成分，Beauty 长尾 NDCG@10 下降 11.3%，尾部 129–3072 成分单独反而更优。Yelp 上 teacher 融合提升发现但降低复购排序，Lite 整体 NDCG 最高、Full 召回最高。

最值得记住：在压缩丢弃语义之前，先用完整谱空间和交互顺序解出有向物品关系。

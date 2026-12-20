---
title: Injecting Flashback-Style Spatio-Temporal Signals into Self-Attention for POI
  Recommendation
title_zh: 将 Flashback 风格时空信号注入自注意力用于 POI 推荐
authors:
- Yijie Zhang
- Congcong Ma
affiliations:
- Independent Researcher
- School of Artificial Intelligence, Jiangxi Normal University
arxiv_id: '2612.28530'
url: https://arxiv.org/abs/2612.28530
pdf_url: https://arxiv.org/pdf/2612.28530
published: '2026-12-17'
collected: '2026-12-20'
category: RecSys
direction: POI 序列推荐 · 时空注意力
tags:
- POI recommendation
- sequential recommendation
- self-attention
- spatio-temporal modeling
- distance-aware negative sampling
one_liner: 提出 STARec，在自注意力得分计算时注入时空调制（周期性、时间衰减、距离衰减），在 Gowalla 上最优，Foursquare 上次优。
practical_value: '- 时空先验可以只加在 attention score 上（加性项），不改动 embedding 或序列结构，保持并行计算；在电商
  session 推荐中可类比注入商品浏览时间间隔、购买时段周期性、价格/类目距离等先验。

  - 采用距离感知负采样：选择与用户最后交互位置最近的 1000 个地点作为 hard negatives，评估更贴近真实业务；电商推荐中可构造基于类目/价格/风格距离的
  hard negatives，提高排序鲁棒性。

  - 消融发现 temporal term 在稀疏数据上可能冗余甚至有害，spatial term 是主要贡献；建议在稀疏行为数据上先验证简单模型，不要强行叠加复杂时间周期先验，需按数据条件选择性注入。

  - attention-based baseline（如 SASRec）本身已经很强，STAttention 的增益是条件性的；落地前应先对比 baseline
  和消融，避免无效复杂度。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：序列 POI 推荐需要同时建模顺序依赖、空间距离和时间信号，但标准自注意力忽略时间间隔、周期性和地理距离。Flashback 风格时空调制在 RNN 模型中有效，但直接迁移到 self-attention 面临两大困难：内积得分可能为负、需要 causal mask。

**方法关键点**：提出 STARec，核心模块 STAttention 在标准注意力得分上加入两个加性项——时间项（结合周期性与时间衰减）和空间项（距离衰减），随后进行 softmax 归一化和加性 causal mask。这种方式只在得分计算阶段注入时空信号，不改变序列结构，保持了并行计算。同时提出 distance-aware negative sampling：选择离用户最后位置最近的 1000 个地点作为负样本，使评估更符合空间现实。

**关键结果**：在 Gowalla 和 Foursquare 上，attention-based 模型占据前两名；STARec 在 Gowalla 上取得最佳 HR+@10 和 NDCG+@10，在 Foursquare 上仅次于 SASRec。分析表明训练损失更低不保证测试表现更好，时间项在稀疏数据上可能冗余甚至有害，空间项是主要贡献。结论是时空信号应选择性注入，并需在数据集特定条件下验证。

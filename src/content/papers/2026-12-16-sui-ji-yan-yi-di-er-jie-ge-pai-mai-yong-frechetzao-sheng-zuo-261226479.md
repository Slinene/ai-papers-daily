---
title: Stochastic Generalised Second-Price Auctions
title_zh: 随机广义第二价格拍卖：用Fréchet噪声做低成本探索
authors:
- Olivier Jeunen
- Eric Koepke
- Benjamin Wang
affiliations:
- Booking.com
arxiv_id: '2612.26479'
url: https://arxiv.org/abs/2612.26479
pdf_url: https://arxiv.org/pdf/2612.26479
published: '2026-12-16'
collected: '2026-12-17'
category: RecSys
direction: 广告拍卖随机探索与离线评估
tags:
- GSP auction
- exploration
- Plackett-Luce
- propensities
- off-policy evaluation
- Fréchet noise
one_liner: 用Fréchet乘法噪声扰动GSP分数，以极低收入损失获得可处理propensities
practical_value: '- 在广告/推荐排序中可以用乘法 Fréchet 噪声替代 epsilon-greedy：线上只需给每个候选 score 乘一个独立随机数，排序和定价共用同一个乘子，工程改动极小；探索会集中在近竞争邻域，收入损失从
  epsilon-greedy 的 1% 级降到 0.003% 级。

  - 该扰动得到 Plackett-Luce 排序分布，item-position propensities 可高效计算，直接支持无偏 learning-to-rank、反事实评估和新排序模型
  OPE；适合电商搜索结果页、信息流广告等有 GSP/eCPM 排序的场景。

  - 乘法噪声保持支付价格为正，并保留对 value maximiser 的 truthful 性质，不会破坏自动竞价生态；在已有 GSP 机制上做小流量实验时，可监控相邻
  rank 替换比例和 reserve floor hit rate，避免 CPC 大幅波动。

  - 如果想估计 position bias 或收集无偏点击反馈，可以优先用扰动机制自动产生相邻 swap，而不是随机 shuffle；论文显示 Fréchet
  高强度下 65-75% 的 displaced impressions 来自相邻 rank，能更高效地提供位置变化。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
确定性 GSP 拍卖按预期 welfare 排序广告，导致曝光与槽位混杂、近失候选不可观测、新排序模型缺乏 counterfactual support。随机化能让这些效应可识别，但在 priced allocation 中通常要付出 welfare 和收入代价。需要一种低成本、且不破坏广告主激励的探索机制。

## 方法关键点
- 提出乘法 Fréchet 噪声：对 score \(s_i=b_i p_i\) 排序时使用 \(\tilde{s}_i=s_i Z_i\)，\(Z_i\sim\text{Fréchet}(\alpha)\)。该策略对货币尺度不变，\(\alpha\to\infty\) 恢复确定性拍卖。
- 排序分布等价于指数赛马：\(T_i=\tilde{s}_i^{-\alpha}\sim\text{Exp}(s_i^\alpha)\)，因此得到 Plackett-Luce 策略，权重 \(w_i=s_i^\alpha\)，item-position propensities 可高效计算。
- 支付规则为 \(c_i=\max(c_{\min}, \tilde{s}_{i+1}/(p_i Z_i))\)，排序和定价共享同一个乘子；与加法 Gumbel 相比，乘法噪声保持支付价格为正，并保留对 value maximiser 的 truthful 性质。
- 对比 baseline 包括 epsilon-greedy、固定 scale Gumbel 和 Adaptive Gumbel。

## 关键实验
在 100M 生产拍卖、200M allocated positions 上回放，每种扰动策略测试 7 个强度，epsilon-greedy 测试 4 个强度。匹配探索率约 1.5-1.8% 时：Fréchet 收入损失仅 -0.003%，epsilon-greedy 损失 -1.108%；Fréchet CPC 变化 -0.002%，Adaptive Gumbel clicks 损失 -0.014%。最高强度下 Fréchet 改变 19% 的 allocated positions，但 65-75% 的 displaced impressions 来自相邻 rank，distinct winning ads 仅增加 0.2%，而 epsilon-greedy 增加 2.8% 且 reserve floor hit rate 相对提升 15%。

## 最值得记住的一句话
用 Fréchet 乘法噪声扰动 GSP score，几乎不损失收入且保留广告主激励，同时提供可处理的 propensities，为无偏 off-policy evaluation 打开大门。

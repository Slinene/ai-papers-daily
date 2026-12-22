---
title: 'Beyond the Click Path: Cross-Entry Order Supervision for Conversion Rate Prediction'
title_zh: 超越点击路径：跨入口订单监督的转化率预估
authors:
- Shuli Wang
- Yinhua Zhu
- Haitao Wang
- Xingxing Wang
affiliations:
- Meituan
arxiv_id: '2612.33820'
url: https://arxiv.org/abs/2612.33820
pdf_url: https://arxiv.org/pdf/2612.33820
published: '2026-12-21'
collected: '2026-12-22'
category: RecSys
direction: 多入口转化率预估 · 跨入口订单监督
tags:
- CVR Prediction
- Multi-Task Learning
- ESMM
- Cross-Entry Supervision
- Calibration
- A-B Test
one_liner: 在点击空间外用未点击订单做正监督，经共享backbone和分解一致性损失提升pCVR且不改线上服务
practical_value: '- 多入口平台可直接复用现有曝光日志：把未点击但下单的 (0,1) 样本从“负样本”改为正监督，额外训练一个 pUOR 辅助 head，线上丢弃，推理
  FLOPs 与 ESMM 完全一致；适合首页/推荐位等用户可跳转搜索、详情页成交的场景。

  - 训练目标增加分解一致性项 L_dec = BCE(Z, ĉŵ1 + (1-ĉ)ŵ0)，梯度按 ĉ 天然路由：未点击订单主要更新 ŵ0，点击未转化主要更新
  ŵ1；可明显改善 pCVR 的 PCOC 校准，业务 A 从 2.43% 降到 1.48%。

  - 先算两个日志指标判断收益：positive expansion = (0,1)/(1,1)（业务 A 6.1x，即归因只保留 1/7 订单）和 κ（下单曝光中的点击率相对偏差）；expansion
  越大、κ 越接近 0，越值得上。若平台闭环点击归因占绝对主导、expansion 接近 0，收益会递减。

  - 作为 drop-in 替换：对 MMoE/PLE/HoME 等 backbone 只需改训练 objective，不改线上打分形式 pCTCVR = pCTR×pCVR；若已有
  ESMM 链路，可低成本迁移。注意这是归因口径下的 GMV 提升，不代表增量 lift，需要 holdout 才能评估真实增量。'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

**动机**

工业多入口平台上，点击不是转化的前提：用户可能跳过曝光入口，通过搜索、推荐或详情页成交。传统 ESMM 类点击链只在 C=1 的曝光上训练 CVR，未点击但下单的 (0,1) 样本被强制标为负，等于把真实订单与无行为等同。业务 A 中归因只保留 1/7 订单作为正样本，监督缺失明显。

**方法关键点**

- 将曝光空间订单率分解为 pEOR = pCTCVR + pUCTCVR，其中 pUCTCVR = (1-pCTR)·pUOR。点击链只估第一项，第二项从未被估计。
- 共享 backbone 上设三个 head：pCTR（全曝光）、主 pCVR（点击样本）、辅助 pUOR（未点击样本，标签为平台级订单 Z）。pUOR 使 (0,1) 首次成为正样本，线上丢弃，服务分数仍为 c*w1。
- 训练损失加入分解一致性 BCE(Z, c*w1+(1-c)*w0)；梯度分析显示其在 (0,1) 时主要更新 w0，在 (1,0) 时更新 w1，起校准作用，共享 backbone 传递跨入口信号。

**实验与结果**

在三个业务日志（A/B/C 日曝光 30M/400K/170K，expansion 6.1/4.2/5.7）上与 ESMM 同 backbone 对比：业务 A 用 HoME 时 pCVR AUC 从 0.7812 提升到 0.7874，PCOC 从 2.43% 降到 1.48%；pCTCVR GAUC 和 pCVR GAUC 均有提升。线上 A/B 一周：revenue +2.3~4.1%，attributed GMV +3.8~6.6%。消融显示共享 backbone 贡献 +0.0047，一致性项 +0.0015，仅点击监督 +0.0011 在种子噪声内，说明增益来自被点击目标丢弃的订单信息。

最值得记住：点击归因下每 7 个订单只留 1 个正样本，CEOS 把未点击订单变成正监督，不改线上服务即可提升排序和校准。

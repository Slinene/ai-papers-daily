---
title: 'CaVE: Comparable-Value Mixture-of-Experts for Ranking Heterogeneous Conversions'
title_zh: 异质转化排序的 Comparable-Value MoE：CaVE
authors:
- Keerthi Gopalakrishnan
- Aysenur Inan
- Abhinav Prakash
- Yokila Arora
- Sushant Kumar
- Kannan Achan
affiliations:
- Walmart Global Tech
arxiv_id: '2612.25649'
url: https://arxiv.org/abs/2612.25649
pdf_url: https://arxiv.org/pdf/2612.25649
published: '2026-12-15'
collected: '2026-12-17'
category: RecSys
direction: 异质转化排序 · 价值感知 MoE
tags:
- learning to rank
- mixture-of-experts
- heterogeneous conversions
- calibration
- CLTV
- value-aware ranking
one_liner: 将异质转化分解为跨类型可比概率与增量价值，用 item-conditioned MoE 避免表征塌缩，线上 CLTV +0.48%
practical_value: '- 当候选是不同转化目标（下单、注册、充值、订阅）且在同一坑位竞争时，不要直接拿原始 label 训同一个 LTR：先把每个 label
  映射到 common event `C_t=1[y_t>0]`，用 per-type focal head 得到可比概率，再在 serving 层乘业务价值；价值口径变化时无需重训（CaVE-M
  模式）。

  - 如果多类型标签空间丰富度差异很大（binary vs count/continuous），标量 per-type 权重无法压缩组内梯度方差；用 concave
  normalization `log(1+y_t)/log(1+M_t)` 压缩长尾，可稳定训练。

  - MoE gate 必须条件在 type/item embedding 上，否则所有类型共享同一 representation，线上会塌缩到只推一个类型；可复用
  item-conditioned gate 设计保持多类型表征不 collapse。

  - 离线评估别只看 expected value 或 EV ratio：要同时看 vNDCG 和 coverage（Simpson index），否则 collapsed
  模型会刷高 EV；线上要监控 per-type exposure share，必要时加 exposure floor。选择模式时：需要可切换价值策略保留 `p_hat·V`
  serving 模式；需要保覆盖/CTR 用 value-in-training 的 utility head（CaVE-V），注意不能 serving 再乘
  V，否则 double-count。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：促销位经常要在不同标签空间、不同价值的转化类型之间做同一个排序：二值开卡/订阅、计数交付/交易、连续现金奖励赎回。标准 LTR 假设标签可比，会让标签空间更丰富的类型主导训练，形成 label-space richness bias；标量 per-type 重加权无法压缩组内 pairwise label-difference 的 CV（Proposition 1），只能重分配跨类型梯度。

**方法关键点**
- 形式化 heterogeneous entity ranking，并把每个原始 label 映射到 common event `C_t = 1[y_t > 0]`，使各类型概率可比。
- 使用 concave label normalization `log(1+y_t)/log(1+M_t)` 压缩 heavy tail，降低 richness bias。
- item-conditioned MoE：gate 以 user features + type embedding 为输入，混合共享 experts 得到 `h_t`；shared gate 只看 user features 会 collapse（Lemma 2）。
- 两个 head：conversion head 产出 `p_hat_t`（focal loss），utility head 产出 `u_t`。
- 两种模式：CaVE-M 训练不用价值，serving 时 score = `p_hat_t · V_t(x)`；CaVE-V 训练时价值加权 ListNet gains，serving 直接排序 `u_t`。
- `V_t(x)` 是外部估计的 incremental 30-day CLTV。

**关键结果**：离线 vNDCG@2，CaVE-M 最高 0.762，EV 0.870，但 coverage 仅 0.332；CaVE-V 以 vNDCG 0.691、EV 0.855 换取 coverage 0.622，并被线上部署。shared-gate 模型 coverage=0 且 vNDCG 仅 0.373，说明不能只看 EV。在线 A/B：30-day CLTR +0.48%，CTR per user +16%；高价值 Conversion 1 +2.70%、Conversion 2 +1.20%，低价值二进制 Conversion 3 -0.60%，Conversion 4 +0.40% 不显著。

**一句话**：异质转化排序要拆成跨类型可比的 conversion probability 与可替换的 incremental value；价值训练注入保覆盖，serving 乘入可重定向，标量 reweighting 和 shared gate 都不解决根本问题。

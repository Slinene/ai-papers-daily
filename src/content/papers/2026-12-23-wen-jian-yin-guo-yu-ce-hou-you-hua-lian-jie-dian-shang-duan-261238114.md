---
title: 'Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics
  in E-Commerce for Cost-Aware Impression Allocation'
title_zh: 稳健因果预测后优化：连接电商短期与长期指标的成本感知曝光分配
authors:
- Keerthi Gopalakrishnan
- Yiming Che
- Parisa Kaghazgaran
- Yokila Arora
- Sushant Kumar
- Kannan Achan
arxiv_id: '2612.38114'
url: https://arxiv.org/abs/2612.38114
pdf_url: https://arxiv.org/pdf/2612.38114
published: '2026-12-23'
collected: '2026-12-24'
category: RecSys
direction: 因果预测后优化 · 曝光分配
tags:
- Causal Inference
- Predict-Then-Optimize
- CVaR
- Dose-Response
- Budget Allocation
- E-Commerce
one_liner: 用连续因果剂量响应+CVaR鲁棒LP，将短期usage因果链到长期GMV，曝光分配显著提升尾部稳定性
practical_value: '- 将短期 engagement（如7天usage）当作连续 treatment dose，用 cross-fitted doubly
  robust estimator 估计 segment-level ADRF，替代相关性预测，能有效避免混淆导致的错误分配；在权益/广告/push曝光分配中可直接复用，尤其是存在自选择偏差的观测日志场景。

  - 用 dose discretization + multiple-choice knapsack LP 做预算分配，而非简单按 causal weight
  排序线性加权；能表达饱和和疲劳，且 LP relaxation 对随机流量拆分是精确的，工程上可解释、可求解。

  - 用 hierarchical scenarios（Bayesian bootstrap + benefit-level shared shock）和 mean-CVaR
  objective 做鲁棒优化，适合新活动/新权益冷启动，防止 optimizer''s curse；预算紧时尾部收益显著，且几乎不牺牲均值。

  - 最优对偶 ν* 给出统一在线仲裁 score：p_ctr * p_cvr * robust_marginal_value - ν*cost，可直接替换现有
  engagement ranking score，把离线预算分配策略转成在线 serving/pacing，并无需重训 engagement 模型。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
电商平台分配稀缺曝光资源时，普遍依赖点击、加购、7天engagement等短期代理指标，但业务真正关心的是长期GMV、留存或LTV。观测日志存在严重混淆：高活跃用户既多用权益又天然高消费，导致短期usage与长期GMV的相关性显著高估因果效应。传统 predict-then-optimize 直接使用相关性预测或局部线性 causal weight，会把预算错误投向饱和甚至有害的 fatigue 权益，且忽略因果模型不确定性，常触发 optimizer's curse。

## 方法关键点
- **因果链路建模**：显式建模 impressions → usage → long-term value，将短期 usage 作为连续干预 dose，用 cross-fitted doubly robust estimator 估计 segment-level ADRF；避免只把 usage 当特征。
- **Dose 离散化与 LP**：将连续 dose 空间离散为 dose grid，转为 multiple-choice knapsack LP；LP relaxation 对随机流量拆分策略精确，且能表达非凹、疲劳响应。
- **鲁棒优化层**：用 hierarchical scenario generator（Bayesian bootstrap 采样不确定性 + benefit-level 结构冲击共享）构造场景集，目标为 mean-CVaR trade-off；对偶可解释为 distributionally robust optimization。
- **在线 serving**：LP 的 budget dual ν* 可作为 causal return-on-spend 阈值，生成线上仲裁 score = p_ctr * p_cvr * marginal_value - ν*cost。

## 关键实验
在 8 benefits × 4 segments 半合成 benchmark 上（含混淆日志、新权益小样本、部署结构冲击），RC-PTO 比 engagement maximization 提升长期 GMV uplift 54%，比 correlational PTO 提升 39%；达到 oracle 期望 uplift 的 83.6%。鲁棒层在几乎不损失均值下，将 CVaR0.05 提升 5%、shortfall 概率降低 64%；预算紧时 CVaR0.1 提升 17%-34%。Ablation 显示 causal modeling 是第一收益来源，full dose-response 优于局部线性化。

## 值得记住的一句话
把短期 engagement 当连续因果 dose，用离散化 LP + CVaR 鲁棒优化做预算分配，短期代理指标与长期 GMV 的优化才真正对齐。

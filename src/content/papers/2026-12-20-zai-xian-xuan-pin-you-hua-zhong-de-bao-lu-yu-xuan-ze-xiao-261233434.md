---
title: Online Assortment Optimization with Exposure and Choice Effects
title_zh: 在线选品优化中的暴露与选择效应
authors:
- Shiwen Ye
- Yuwen Wang
- Junhui Wang
affiliations:
- The Chinese University of Hong Kong
arxiv_id: '2612.33434'
url: https://arxiv.org/abs/2612.33434
pdf_url: https://arxiv.org/pdf/2612.33434
published: '2026-12-20'
collected: '2026-12-22'
category: RecSys
direction: 在线选品优化 · 动态偏好建模
tags:
- Assortment Optimization
- MNL
- Online Learning
- Exposure Effect
- Choice Effect
- Regret Analysis
one_liner: 提出ECD-MNL模型同时刻画展示与选择历史对用户偏好的动态影响，并给出次线性regret在线算法
practical_value: '- 在推荐/广告的连续会话场景中，不要只把“曝光未点击”当负样本；曝光本身会通过疲劳或熟悉度改变偏好。可仿照 ECD-MNL，用
  item feature 上的线性递归维护用户状态，固定参数维度，避免随历史增长而爆炸。

  - 选品/坑位组合优化时，若 catalog 很大，可参考文中的动态规划线性化：将 assortment 组合价值分解后在 O(N) 内求解，适合接入实时重排或广告组合选择。

  - 在线学习可以按 epoch 分阶段：先用 penalized MLE 估计偏好和状态参数，再用 basis approximation 近似 average-reward
  bias 做 planning；这比每步重新规划更稳定，且 regret 有保证。

  - 归因和消融要同时保留展示历史和选择历史：如果把曝光带来的疲劳/强化效果强行并入点击信号，可能引入线性 regret 级别的偏误；在 KuaiRand 数据上该模型也验证了
  exposure/choice effect 方向相反，适合作为用户状态特征加入 ranker。'
score: 7
source: arxiv-stat.ML
depth: abstract
---

动机：在线选品通常只建模展示或只建模选择后的状态更新，忽略另一侧会造成偏好估计偏差；曝光疲劳/熟悉度与点击/消费后的兴趣强化或 satiation 会同时影响后续偏好。

方法要点：将历史展示与选择分别通过 item feature 上的线性递归耦合参数矩阵，组成固定维度的 ECD-MNL；证明参数可识别与 average-reward 最优性，并给出省略任一历史的线性 regret 下界。未知参数下采用 epoch 式在线学习：penalized MLE 估计模型参数，用 basis 近似平均奖励偏差，再以 DP 求解每次 linearized assortment 问题，复杂度为 catalog size 线性。

关键结果：给出 planning error bound 和高概率 regret bound，估计项为次线性；模拟与 KuaiRand-1K 显示 reward 稳定超过基准，choice prediction 提升，且暴露效应与选择效应方向相反。

---
title: Adaptive Calibration for Reliable Recommendations
title_zh: 面向可靠推荐的自适应校准框架
authors:
- Nitin Bisht
- Huan Huo
- Xiuwen Gong
- Guandong Xu
affiliations:
- University of Technology, Sydney
- The Education University of Hong Kong
- Wuhan University
arxiv_id: '2612.38501'
url: https://arxiv.org/abs/2612.38501
pdf_url: https://arxiv.org/pdf/2612.38501
published: '2026-12-23'
collected: '2026-12-24'
category: RecSys
direction: 推荐系统自适应校准与风险控制
tags:
- adaptive calibration
- risk control
- recommendation systems
- online learning
- set-valued prediction
- reliable recommendations
one_liner: 提出 CARE 框架，通过损失监控与阈值重校准，为任意骨干推荐器提供可变大小推荐集及有限样本风险保证
practical_value: '- 无侵入式包装已有推荐模型：CARE 作为 wrapper 包裹任意骨干模型，无需重新训练；在电商推荐中可快速上线，对现有排序/召回服务增加“输出集合大小自适应”层。

  - 在线监控行为漂移并触发阈值重校准：针对大促、季节变化等场景，利用 loss-based monitoring 检测用户行为分布变化，动态调整推荐列表长度/截断阈值，平衡效用与风险。

  - 输出可变长度集合以控制风险：当模型不确定性高时增大推荐集，低时缩小，可应用于广告位数量动态分配或商品卡片瀑布流展示，提升整体收益。

  - 有限样本统计保证可支撑业务决策：理论保证推荐质量的 risk control，便于向业务方承诺点击率/转化率下限，尤其在需要合规或 SLA 的场景。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：现代推荐系统离线训练后固定参数部署，但用户行为在部署期间会显著演变，导致排名效用随时间退化，且难以对推荐质量提供形式化保证。

**方法关键点**：CARE 是一个自适应校准框架，可包裹任意骨干推荐器，输出可变大小的推荐集，并在交互流上提供有限样本性能保证。框架包含两个核心模块：
- 基于损失的监控模块：定位行为变化并触发阈值重校准；
- 在线聚合规则：动态重加权候选集预测器，促进紧凑推荐集。

**关键结果**：理论给出 utility-based risk control 的有限样本保证，以及期望集合大小相对于最佳组成预测器的上界。在多个数据集和骨干模型上的实验表明，CARE 在保持统计保证的同时，提升了鲁棒性并维持紧凑的推荐集合。

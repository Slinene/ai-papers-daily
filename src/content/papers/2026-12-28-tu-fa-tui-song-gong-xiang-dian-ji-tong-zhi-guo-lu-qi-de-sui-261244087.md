---
title: 'Pushes in a Burst Share Their Clicks: Randomized Evidence from a Notification
  Filter'
title_zh: 突发推送共享点击：通知过滤器的随机实验证据
authors:
- Yufan Liu
- Bharath Narasimhan
affiliations:
- Meta
arxiv_id: '2612.44087'
url: https://arxiv.org/abs/2612.44087
pdf_url: https://arxiv.org/pdf/2612.44087
published: '2026-12-28'
collected: '2026-12-29'
category: RecSys
direction: 推送通知频控 · 因果推断
tags:
- push notifications
- substitution
- randomized experiment
- uplift
- offline policy evaluation
- causal inference
one_liner: 随机holdout证实突发推送间替代效应强，同类型短间隙推送增量被高估，简单间隙+类型规则显著减少误删损失
practical_value: '- 在推送/广告/消息触达策略中，可直接加两个低成本特征：距上次同类型触达的时间间隔、是否同类型；论文显示在线下裁剪10%推送时，给粗粒度分数加上这两个特征后点击损失降低44%（相对仅用分数）。\n-
  做uplift模型或频控策略时，建议设置随机holdout cohort：对每个候选以固定小概率随机扣留，记录分数和决策时间。日志会高估疲劳/替代效应持续时间（日志显示几小时，随机估计仅1-2小时），随机化才能得到可靠的gap
  penalty。\n- 离线评估批量移除/频控时，不要简单累加单条uplift：同用户短时间同类型推送同时移除时，损失会显著高于单条之和（<10s间隔多66%）。需要加入pairwise
  interaction项，或对burst整体评估。\n- 电商促销/广告重定向中，同类型密集曝光（相似商品推送、优惠券）在5分钟内替代性强：建议thin burst（削减部分）而不是完全删除或拉长到几小时间隔，因为效应在1-2小时后已近零。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
社交网络上的推送通知由评论、提及、直播等事件密集触发，过滤系统必须决定发送哪些。现有过滤器通常按预测点击给每个push打分，但突发（burst）内的push彼此替代：一个push被点击往往意味着另一个push会失去该点击。日志无法区分是前一push抢走点击，还是burst本身内容/时机更差，因此需要随机化实验来测量替代效应。

## 方法关键点
- 在线上过滤器中内置随机holdout：随机用户组内，每个候选打分后以固定小概率p独立扣留，记录分数和决策时间；用12天数十亿候选，另有5天复制验证。
- 定义恢复率（recovered share）：扣留push k后，后续1小时内其他push获得的点击占k原本丢失点击的比例；定义gap penalty：扣留k对k+1点击率的相对提升，按间隔分箱估计。
- 用Möbius展开/低阶交互模型估计移除一组push的增量损失，包含单条效应δ_k和pairwise interaction I_kl，避免简单累加单条效应低估损失。
- 仿真验证：即使真实无gap penalty，仅由burst结构和日志数据也能产生类似长时疲劳的曲线，证明随机化必要。

## 关键实验与数字
- 恢复率：下一候选在1分钟内时，60%的丢失点击被后续push在一小时内恢复；1-5分钟为22%，5-60分钟仅6%；总体恢复只有6%，因为多数被扣留push之后一小时内没有后续候选。
- gap penalty：10s-1min +26%，1-5min +14%，5-60min +6.6%，1-2h近零；而日志在1-2h仍显示35%峰值惩罚，随机估计仅5%。
- 成对移除：两条push间隔<10s时同时移除，损失比单条效应之和高66%；10s-1min高52%。
- 离线裁剪10%推送：仅用粗粒度分数损失为随机移除的72.65%，加上gap+type后为40.55%，相对少损失44%；gap+type单独也能到62.48%。

## 最值得记住的一句话
一个push若一分钟内有后续候选，发送只增加40%的点击；同类型短间隙（≤5min）的push应该被thinning，而日志会高估疲劳持续时间数倍。

---
title: 'Fast, Cheap, and Faithful: A Regional Sandbox for Autonomous RecSys Research'
title_zh: 区域沙箱：快速、廉价且高保真的自主推荐系统研究环境
authors:
- Yi Wu
- Klemen Kloboves
- Ruixiao Sun
- Daokun Jiang
- Mengyu Fu
- Yujie Zhou
- Libo Wang
- Yincheng Mao
- Zhenrui Yue
- Bhaswati Das Gupta
affiliations:
- Google
- Google DeepMind
arxiv_id: '2612.30146'
url: https://arxiv.org/abs/2612.30146
pdf_url: https://arxiv.org/pdf/2612.30146
published: '2026-12-18'
collected: '2026-12-21'
category: Eval
direction: 区域数据沙箱加速推荐评估
tags:
- sandbox
- offline evaluation
- streaming recommendation
- LLM agents
- data subsampling
- regional isolation
one_liner: 用单一自包含区域数据训练原生产架构，实现速度快且对生产方向判断更准的推荐评估沙箱
practical_value: '- 评估环境搭建：如果业务有国家/区域/城市等封闭流量，可构建区域沙箱，保留完整生产模型与特征，而非缩小模型或随机采样；训练速度可提升一个数量级，适合快速迭代。

  - 离线物化：将区域日志预解析为训练快照存盘，绕过流式解析与预处理瓶颈，在相同资源下进一步加速约9倍；可把此模式用于日常离线消融。

  - 多评估者Agent：用共享 journal 记录 sandbox/full-size、offline/online 各评估结果，让代理先用便宜沙箱探索、再提升到全量验证，并把迁移失败的方向记录回日志；适合内部实验平台与
  LLM agent 结合。

  - 超参与数据量适配：小数据训练保持 batch size 会减少步数，需提高 LR（论文约 4x）以恢复模型质量；区域沙箱离线 A/A 噪声低约 40%，更适合检测
  <3 bps 的小效应，推荐做成熟模型的微迭代。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：LLM agents 让推荐模型想法的生成和实现变成小时级，但生产评估仍是周-月级瓶颈：离线对比需数天训练，在线 A/B 需数周。随机子采样可以加速，但会稀疏化用户-物品交互图，降低模型质量。需要一种快速、便宜、忠实的评估沙箱。

**方法关键点**：
- 保持生产架构、训练管线、特征完全不变，只把训练数据缩小到一个小而自包含的区域（约占 4% 数据），保留密集局部交互。
- 两种模式：online streaming 模式连续训练区域数据流，用于 live A/B；offline materialized 模式预解析快照到磁盘，去除重复日志解析和预处理瓶颈。
- 超参数适配：数据减少约 25 倍，batch size 不变导致每日步数减少 25 倍；将学习率提高 4 倍，AUC 提升约 0.5%。
- 多评估者 agent 框架：通过共享 journal 协调 sandbox/full-size、offline/online 评估，代理周期性唤醒、更新实验状态、停止不 promising 的实验并异步启动新实验。

**关键实验**：
- 在主要短视频平台排名模型上，live regional experiment：等量随机采样模型的满意用户参与度相对 production 下降约 5%，而 Region Sandbox 持平。
- 训练速度：online 模式约 10 倍快于生产，offline 模式约 90 倍快，且只用一半加速器芯片。
- 离线 A/A 噪声：pooled std 为 0.95 bps vs 1.60 bps，约低 40%。
- 方向一致性：29 个生产变更中，Region Sandbox 方向一致 24 个（83%），small data sandbox 仅 19 个（66%）；在小效应 <3 bps 上优势更明显（10/12 vs 6/12）。
- 案例：优化器、embedding、架构等 sandbox 验证的生产 gain 最高 +0.1% AUC；新 backbone 提升吞吐近 19% 且 +0.04% AUC；能搜索 90% dense 参数等 AUC 解。

**最值得记住的一句话**：保持生产架构不变，用一个小而自包含的区域数据训练，可以在约 1/10 成本下获得比等量随机采样更忠实、噪声更低的推荐评估信号。

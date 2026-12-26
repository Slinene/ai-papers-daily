---
title: Do Recommender Systems Serve Users with Accessibility Needs? Introducing the
  AccessRec Benchmark
title_zh: 推荐系统是否服务无障碍需求用户：AccessRec基准
authors:
- Van Quoc Chuong Nguyen
- Tong Chen
- Hung Vinh Tran
- Shazia Sadiq
- Jie Wang
affiliations:
- The University of Queensland
arxiv_id: '2612.38365'
url: https://arxiv.org/abs/2612.38365
pdf_url: https://arxiv.org/pdf/2612.38365
published: '2026-12-23'
collected: '2026-12-26'
category: RecSys
direction: 公平性推荐基准 · 无障碍需求
tags:
- Fairness
- Accessibility
- Benchmark
- POI Recommendation
- Debiasing
- Evaluation
one_liner: 构建AccessRec基准，标注5,522名有障碍需求用户，发现其推荐准确率系统性低于普通用户
practical_value: '- 借鉴自披露文本挖掘：从用户评论/反馈中识别特殊需求群体（如无障碍、老年、敏感人群），可作为电商/推荐中缺失敏感属性的弱标签来源，用于公平性审计。

  - 评测体系启示：不要只看整体 AUC/NDCG，应按业务关键少数群体切分指标，监控组间准确率差距；尤其注意“交互更多反而效果更差”的反直觉现象。

  - 插件式去偏方法（如 re-ranking、正则化）在不同模型、数据集上表现不稳定，业务中需针对具体场景做离线评估再上线，不能期望通用公平性插件一劳永逸。

  - 地理位置/POI推荐场景的公平性设计可迁移到电商同城服务、本地生活推荐，需在特征与损失函数中显式引入无障碍相关信号。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**
推荐系统公平性研究通常按年龄、性别、交互频率等易获取属性分组，但“无障碍需求”这类敏感属性从未在数据集中记录，导致少数群体被系统性忽略。POI推荐（如酒店、餐厅）中，有障碍需求用户往往有特殊访问要求，但其数据稀疏，模型难以捕获。

**方法与关键点**
- 从 Yelp 和 TripAdvisor 两个平台、3 个地区采集 130,161 名用户，分析近百万条评论。
- 三名标注员基于文本证据联合识别 5,522 名自我披露无障碍需求的用户，构建 AccessRec 基准。
- 评测 17 个推荐器，覆盖协同过滤、序列推荐、生成式推荐等范式。
- 进一步分析交互模式与学习表征，评估 5 种插件式去偏方法。

**关键结果**
- 有障碍需求用户平均交互更多，但所有推荐器在该群体上的准确率均显著低于普通用户。
- 交互模式和表征分析显示该差距并非简单的数据量或流行度偏差所致。
- 5 种去偏方法在组内效用与组间公平之间无法取得一致的平衡，不同推荐器和数据集上表现不稳定。

**结论**
需要专门的 accessibility-aware 推荐系统设计，AccessRec 可作为该方向的基础评测资源。

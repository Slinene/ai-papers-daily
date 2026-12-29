---
title: 'GR-MARC: Group-Robust Multi-Attribution Reward Calibration for Long-Term User
  Retention in Short-Video Recommendation'
title_zh: 短视频长期留存优化：群组鲁棒多归因奖励校准框架 GR-MARC
authors:
- Dezhao Yang
- Jingnan Bai
- Xiping Ni
- Yinxiao Yu
- Xiaoshuang Chen
arxiv_id: '2612.41843'
url: https://arxiv.org/abs/2612.41843
pdf_url: https://arxiv.org/pdf/2612.41843
published: '2026-12-25'
collected: '2026-12-29'
category: RecSys
direction: 留存优化 · 延迟反馈 · DRO
tags:
- Delayed Feedback
- User Retention
- Group DRO
- Multi-Attribution
- GRPO
- Short-Video Recommendation
one_liner: 分离离线长期奖励学习与在线实时策略，用行为分组 DRO 与会话相对优势校准提升留存
practical_value: '- 双流解耦思路可迁移到电商 LTV/复购/留存优化：用 T-N 天成熟转化/回访标签训练长期价值模型，实时流只学 CTR/CVR，避免延迟正样本当负样本；长期模型输出只作为校准信号，不直接参与实时梯度更新。

  - 行为分组 + 组级 χ²-DRO 适合长尾用户建模：按活跃度、价格带、品类偏好等进行分组，在训练目标上自动对高 loss 组加权，替代手工 upsample，尤其适合新客、低活跃、高价值人群的稳定学习。

  - 会话内相对优势比绝对 LTV 分数更适合排序/重排：在候选集或 session 内对长期价值做 z-score / softmax 相对化，再与即时目标结合，避免不同用户/场景下绝对分不可比的问题，可复用
  GRPO 的 group-relative advantage 思想。

  - 多归因奖励可用于电商商品/店铺/品类三层回访建模，给 RL reward 或重排模型提供更丰富长期信号；若资源有限，可先做店铺级和品类级回访，不直接预测单品复购。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**

短视频推荐不能只优化即时互动，长期留存才是关键。但用户行为偏好高度异质：同样是长看、点赞或关注，不同用户回访路径完全不同，统一建模难以准确归因。同时，可靠的回访标签需要 7 天窗，而实时反馈新鲜但不完整，延迟监督与在线响应之间存在天然矛盾。既有 delayed feedback 方法主要纠偏标签缺失，对异质性留存归因和在线策略校准关注不足。

**方法关键点**

GR-MARC 采用双流框架：
- 离线流用 T-7d 历史交互和成熟 7 天回访标签训练多归因奖励模型；实时流用当前会话新鲜交互优化有效观看策略。
- 多归因奖励覆盖 user-video / user-author / user-cluster 三个回访目标，捕捉不同颗粒度的长期价值。
- 行为驱动分组：基于长看、点赞、关注倾向，GMM 划分高低组，组合为 8 个行为群体。
- 组自适应 Meta 网络：共享编码器 + 组特定参数变换，兼顾共性表示与组级偏好。
- 组级 χ²-DRO：minimax 优化自动为高平均损失组加权，对偶到一维优化，缓解稀疏组监督不足。
- 对比 teacher-student 迁移：行为条件教师专家提供多正例对比信号，促进跨组知识共享。
- GRPO 风格校准：将预测长期奖励在 session 内标准化得到相对优势，再用优势加权似然校准实时排序分布，避免等待新回访标签。

**关键实验**

离线在 KuaiRand-1K 时序回放协议下，覆盖 31 天、1000 用户、约 1170 万曝光。GR-MARC 的 effective-consumption AUC 达到 0.7828，优于 READER 0.7801、DEFUSE 0.7751 等 delayed-feedback baseline；双流配置比仅离线流高 0.0036，比仅在线流高 0.0083。生产 A/B 测试中，7 日留存 LT7 相对提升 0.048%，小时级 HLT7 提升 0.059%，平均 App 使用时长提升 0.080%，点赞/关注 UV、PV 均有显著提升。消融显示多归因、Meta adaptation、Group DRO、对比迁移、GRPO 校准各自都有正向贡献，尤其去掉多归因后 AUC 骤降至 0.7684。

**最值得记住的一句话**

用成熟离线标签学「值得回访」的多层次长期价值，再把它作为 session 内相对优势注入实时策略，是平衡长期可靠监督与在线响应性的有效方式。

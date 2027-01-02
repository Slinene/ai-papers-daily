---
title: Modeling Longitudinal Patient States with an EHR World Model
title_zh: 用 EHR 世界模型建模纵向患者状态
authors:
- Zikun Wan
- Pengcheng Qiu
- Jiaen You
- Hanyong Sun
- Yanfeng Wang
- Ya Zhang
- Weidi Xie
- Taihua Yang
- Chaoyi Wu
affiliations:
- Shanghai Jiao Tong University, Shanghai, China
- Department of Liver Surgery, Renji Hospital, Shanghai Jiao Tong University School
  of Medicine, Shanghai, China
- Shanghai Key Laboratory of Precision Gene Editing and Clinical Translation, Shanghai,
  China
- Sino-German Gene and Cell Therapy Center, Renji Hospital, School of Medicine, Shanghai
  Jiao Tong University, Shanghai, China
arxiv_id: '2612.51114'
url: https://arxiv.org/abs/2612.51114
pdf_url: https://arxiv.org/pdf/2612.51114
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 医疗世界模型 · 序列表示学习
tags:
- EHR
- World Model
- Transformer
- Self-supervised
- Transfer Learning
- Clinical Prediction
one_liner: 1B 参数 EHR 世界模型，语义感知事件 tokenizer + 因果 Transformer，在 150 个临床任务上领先
practical_value: '- **语义感知事件 tokenizer 可直接借鉴到用户行为序列建模**：将异构事件（点击、加购、支付、曝光）与上下文（商品属性、活动标签）映射到统一语义空间，用预训练语言模型或可学习
  embedding 融合，减少人工特征工程，提升序列模型对稀疏/长尾事件的泛化。

  - **两阶段训练范式适合推荐系统用户状态预训练**：先在大规模用户轨迹上做自监督下一事件预测（类似 next-item prediction），再在下游任务（CTR
  预估、LTV 预测）上多任务微调；这种方法能学到通用用户状态表示，无需为每个任务单独建模。

  - **线性探测作为快速评估预训练表示质量的手段**：在推荐召回或排序特征上，可用线性分类器快速检验新特征/预训练模型是否带来增益，避免直接上重型模型试错，尤其适合资源有限的团队。

  - **世界模型视角对 Agent 与长周期用户建模有启发**：将用户交互视为观察（observation）与干预（intervention）序列，用潜在状态统一表征用户实时兴趣，可用于电商
  Agent 的策略学习——根据历史序列预测用户未来行为并动态调整推荐策略。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

## 动机
纵向 EHR 数据具有长、不规则事件序列和异构测量，传统方法难以建模患者状态的动态演化。世界模型框架可将患者状态表示为潜在向量，并预测未来临床结局。

## 方法关键点
- **语义感知事件 tokenizer**：把临床事件（诊断、用药、实验室检查等）编码为语义向量，处理异构和缺失问题。
- **因果 Transformer**：基于 token 序列生成患者潜在状态，支持自回归预测未来事件。
- **两阶段训练**：先在 MIMIC-IV 和 eICU 上做自监督轨迹建模（预测下一事件），再执行多任务预测学习（多种临床任务联合微调）。
- **评估方式**：150 个临床任务，5 个数据源，线性探测评估表示质量。

## 关键结果
- 在 110/150 个任务上取得最高 AUROC（73.3%），141 个任务匹配或接近最佳（94.0%）。
- 在 MIMIC-IV 和 eICU 的结局预测、用药后测量预测上领先。
- 外部泛化：EHRSHOT 14 任务平均 AUROC 0.739（次优 0.683）；儿科肝移植 19 标记 0.805（次优 0.773）；肿瘤试验严重不良事件 9 试验 0.691（次优 0.684）。

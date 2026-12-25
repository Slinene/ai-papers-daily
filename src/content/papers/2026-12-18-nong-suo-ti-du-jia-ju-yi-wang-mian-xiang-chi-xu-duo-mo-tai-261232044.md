---
title: 'Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for
  Continual Multimodal Learning'
title_zh: 浓缩梯度加剧遗忘：面向持续多模态学习的主导方向投影
authors:
- Chengxiang Huang
- Haopeng Zhang
- Yuzhe Han
- Rui Dai
- Kaikui Liu
- Xiangxiang Chu
- Piotr Koniusz
affiliations:
- Amap Alibaba
- University of Tübingen
- University of New South Wales
- CSIRO
arxiv_id: '2612.32044'
url: https://arxiv.org/abs/2612.32044
pdf_url: https://arxiv.org/pdf/2612.32044
published: '2026-12-18'
collected: '2026-12-25'
category: Training
direction: 多模态 LLM 持续学习防遗忘
tags:
- Continual Learning
- LoRA
- Multimodal LLM
- Catastrophic Forgetting
- Gradient Projection
- DiGPro
one_liner: 揭示 LoRA 持续微调中遗忘源于梯度在共享敏感参数上的集中更新，提出 DiGPro 投影主导梯度方向抑制遗忘
practical_value: '- 在电商多模态搜索/推荐模型持续新增任务或模态时，用 LoRA 持续指令调优可降低全量微调成本，但要监控梯度更新的集中度：新任务梯度若集中在少量参数上，会成倍干扰旧任务；可通过计算
  diagonal Fisher 或梯度能量分布提前识别高风险更新。

  - DiGPro 不保存旧任务数据或旧子空间，只维护近期梯度方向短缓冲区做投影，工程落地轻量：可作为 optimizer 的梯度修改步骤插入现有持续训练 pipeline，无需重构存储或回放系统。

  - 自适应秩选择从近期梯度中提取主导子空间，避免了手动设置子空间维度，适合自动化增量训练和频繁上新品类/新任务的场景；投影掉与近期主导方向平行的梯度分量，保留正交方向更新，能减缓新任务对已有能力的覆盖。

  - 该方法的思想可迁移到个性化推荐模型持续更新：当用户兴趣漂移或新增推荐场景时，对近期更新主导方向做投影可保护长期兴趣建模能力，但需要验证在传统点击率/转化率模型上的适用性。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：MLLM 在顺序任务上微调会遇到灾难性遗忘，即便采用 LoRA 减少可训练参数，遗忘依然显著。通过分析 LoRA 参数的对角 Fisher 信息，发现遗忘不只是因为跨任务共享高敏感参数，更关键的是更新在这些共享参数上的**集中度**：部分任务把更新均匀分布到各参数，另一些任务则将大部分更新集中在很窄的参数子集上，对旧任务依赖的参数造成不成比例干扰；这种集中现象进一步体现在近期梯度的主导方向上。

**方法关键点**：提出 Dominant-direction Gradient Projection (DiGPro)。维护一个近期梯度方向的短缓冲区，对其提取主导子空间并采用自适应秩选择确定子空间维度；在每个优化步中，将与主导子空间平行的梯度分量进行衰减，从而减少对旧任务关键方向的干扰。DiGPro 不需要任何旧任务数据，也不存储旧任务子空间，完全基于当前梯度历史在线操作。

**关键结果**：在跨模态和视觉中心持续学习基准上，DiGPro 一致地降低遗忘，并在最终任务性能上取得有竞争力的结果；代码已开源。

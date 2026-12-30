---
title: 'Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference'
title_zh: Code2Pref：以视觉代码构建多模态偏好数据
authors:
- Tianyi Xiong
- Chenxi Liu
- Chunyuan Deng
- Jinfa Huang
- Kaiyu Zhang
- Xiaofang Wang
- Ramani Duraiswami
- Xiaoyu Sun
- Shuyan Dong
affiliations:
- Meta Superintelligence Labs
- University of Maryland, College Park
- Rice University
- University of Rochester
arxiv_id: '2612.45136'
url: https://arxiv.org/abs/2612.45136
pdf_url: https://arxiv.org/pdf/2612.45136
published: '2026-12-27'
collected: '2026-12-30'
category: Training
direction: 多模态偏好数据构造与奖励模型训练
tags:
- Multimodal
- Reward Model
- Preference Data
- SVG
- Visual Generation
- RLHF
one_liner: 用 SVG 代码构造可检查的偏好对，提升视觉奖励模型评估与 RL 对齐效果
practical_value: '- **可控负样本生成**：在电商商品图/广告创意评估中，可用结构化描述（类似 SVG 属性）定义关键视觉属性（布局、配色、文字、主体位置），通过约束编辑自动生成偏好对，比人工标注或随机采样更高效，且能覆盖具体失败模式。

  - **代码级差异作为监督信号**：训练奖励模型时，不仅给图像对比，还提供代码 diff 作为推理监督，可让模型学会关注细粒度属性差异，提升对生成素材（如 banner、主图）的
  prompt 遵循度判断。

  - **约束驱动排序替代成对编辑**：当业务中难以做受控编辑时，可基于约束对独立生成的候选进行自动打分排序，筛选出偏好对，降低对配对数据的依赖。

  - **跨域迁移验证**：该工作证明代码构造的偏好数据能迁移到通用视觉域，说明在业务中若缺少大规模人工偏好标注，可先在小范围结构化场景（如商品图模板）生成合成偏好，预训练奖励模型后再迁移到真实素材评估。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：视觉生成奖励模型依赖偏好数据，但人工偏好收集昂贵且只能事后比较，自然语言 rubric 方法无法直接检查视觉空间。  
**方法**：Code2Pref 以 SVG 程序为接口，从 prompt 推导可执行约束，通过程序的可控编辑或基于约束的独立样本排序生成偏好对，并用代码检查与视觉检查筛选。训练时，代码级差异额外监督奖励模型的推理过程。  
**结果**：在五个偏好基准上，Code2Pref 提升两个 VLM 骨干的整体准确率，超过用人类偏好数据训练的对照模型，匹配或超过领先开源生成式奖励模型；作为 RL reward 时，持续改善扩散模型的文本到图像生成质量。

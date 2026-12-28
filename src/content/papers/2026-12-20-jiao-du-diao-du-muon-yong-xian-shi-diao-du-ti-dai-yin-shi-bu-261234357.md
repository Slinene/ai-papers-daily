---
title: 'Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule'
title_zh: 角度调度 Muon：用显式调度替代隐式步长衰减
authors:
- Chengxiang Huang
- Haopeng Zhang
- Rui Dai
- Kaikui Liu
- Xiangxiang Chu
- Piotr Koniusz
affiliations:
- Amap Alibaba
- University of New South Wales
- CSIRO
arxiv_id: '2612.34357'
url: https://arxiv.org/abs/2612.34357
pdf_url: https://arxiv.org/pdf/2612.34357
published: '2026-12-20'
collected: '2026-12-28'
category: Training
direction: 优化器改进 · Muon 变体
tags:
- Optimizer
- Muon
- Angle-Scheduled
- Training Dynamics
- Language Modeling
one_liner: 提出 ASM，将 Muon 优化器的更新长度设为权重范数的固定比例，消除隐式步长衰减
practical_value: '- 在大规模推荐模型或 LLM-based RecSys 训练中，可尝试用 ASM 替换 AdamW，尤其对矩阵参数较多的模型（如
  MLP、Attention 层），Muon 系列已有竞争力，ASM 进一步提升稳定性。

  - ASM 的显式角度步调度思路可借鉴：控制更新相对权重范数的比例，避免训练后期有效步长过小，对需要长训练周期的模型（如大规模 CTR 模型）可能改善收敛。

  - 实现简单，仅增加范数计算，无额外正交化或梯度开销，适合快速在现有训练框架中集成实验。

  - 对 embedding 层等非矩阵参数可能不直接适用，但可探索将类似思想扩展到其他参数类型。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：Muon 优化器通过正交化动量固定每步更新的范数，但观察到权重范数在训练中持续增长，导致更新范数相对权重越来越小，即使学习率不变，实际有效步长（角度步）也在衰减，形成隐式步长衰减。这限制了训练后期参数更新幅度，影响收敛。

**方法关键点**：提出 Angle-Scheduled Muon (ASM)，保持 Muon 的正交化更新方向，但将更新长度设置为当前权重范数的一个预设比例，从而让每个权重矩阵遵循显式定义的角度步调度。这样替代了由权重增长被动决定的隐式衰减，使学习率调度直接控制角度步变化。ASM 是 Muon 的即插即用修改，仅需额外计算范数，不增加正交化或梯度评估开销。

**关键结果**：在语言建模和图像分类任务上，ASM 一致优于原始 Muon 及近期 Muon 变体，且计算开销有限。具体数字未在摘要中给出，但表明显式角度调度能有效提升训练效果。

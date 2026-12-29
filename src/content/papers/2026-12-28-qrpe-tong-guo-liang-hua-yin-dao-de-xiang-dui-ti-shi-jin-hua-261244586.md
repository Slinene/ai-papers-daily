---
title: 'QRPE: Taming Quantization Errors via Quantization-guided Relative Prompt Evolution'
title_zh: QRPE：通过量化引导的相对提示进化驯服量化误差
authors:
- Haiyang Xiao
- Weiqing Li
- Guohua Liu
- Yuewei Zhang
affiliations:
- Alibaba Cloud Computing
arxiv_id: '2612.44586'
url: https://arxiv.org/abs/2612.44586
pdf_url: https://arxiv.org/pdf/2612.44586
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM 量化 · 校准数据合成
tags:
- PTQ
- Quantization
- Prompt Evolution
- Calibration Data
- Training-free
- LLM Deployment
one_liner: 训练免框架，以量化损失为奖励进化提示来合成校准数据，提升 INT4 量化后 LLM 精度
practical_value: '- 线上部署 LLM 做推荐/搜索时，量化是常见降本手段，QRPE 提供一种无需人工标注、用量化反馈自动生成校准集的方法，可直接替代静态校准数据集。

  - 相对比较机制不依赖 ground-truth labels，只用量化损失作为 reward，适合推荐/生成场景中缺乏干净标签或标签昂贵的任务，可快速为新的量化器或模型版本生成适配的校准样本。

  - 思路可迁移到其他 feedback-driven 数据合成：例如用线上延迟、推理质量、业务指标作为 reward 进化 prompt，生成对部署环境更鲁棒的输入分布。

  - 工程实现上离线完成、无训练成本，可作为 CI/CD 中量化部署前的自动校准步骤，定期针对新模型权重重新合成校准数据。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：PTQ 虽然能降低 LLM 部署成本，但激活离群值常导致量化后精度明显下降。传统校准依赖静态数据集，难以覆盖模型最量化敏感的特征分布。

**方法关键点**：QRPE 是一个训练免校准数据合成框架。它不依赖真实标签，而是通过相对比较机制优化生成提示：先让模型生成一组候选输出，以量化损失作为奖励信号评估每个候选的量化鲁棒性，再用自然语言反馈迭代进化提示，使后续生成的校准样本偏向“量化友好”模式。整个流程仅靠量化器自身的反馈驱动，不需要外部标注。

**关键结果**：在 Qwen3-8B 的 INT4 量化下，五个常识推理和科学知识基准上平均准确率比 GPTQ 高 1.19 点，比 FAQ 高 0.62 点；在四个模型家族上验证有效。跨不同内部目标的量化器表现泛化，将量化损失替换为随机奖励后性能全面下降，证明奖励信号确有贡献。

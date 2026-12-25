---
title: Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training
title_zh: LLM 真的忘了吗？测量后训练阶段的事实回忆
authors:
- Thomas De Min
- Dawid J. Kopiczko
- Stéphane Lathuilière
- Elisa Ricci
- Massimiliano Mancini
- Yuki M. Asano
affiliations:
- University of Trento
- University of Technology Nuremberg
- Inria, Univ. Grenoble Alpes, CNRS, LJK
- Fondazione Bruno Kessler
arxiv_id: '2612.38888'
url: https://arxiv.org/abs/2612.38888
pdf_url: https://arxiv.org/pdf/2612.38888
published: '2026-12-22'
collected: '2026-12-25'
category: Eval
direction: LLM 后训练遗忘评估
tags:
- LLM
- post-training
- forgetting
- factual recall
- evaluation
- knowledge retention
one_liner: 提出逐事实概率追踪与 certified bit 下界，发现召回波动大，先前方法高估持久遗忘。
practical_value: '- 在微调/RLHF/推理轨迹训练后，不要只比较两个 checkpoint 的整体事实准确率；对关键事实（商品属性、政策规则等）逐条做多次采样，估计
  recall probability 的动态曲线，区分随机波动与真实遗忘。

  - 当观察到某个事实“消失”时，先重复 rollouts（如 temperature 采样）确认是否为采样噪声，避免误判为灾难性遗忘导致昂贵回滚。

  - 引入 bits 级知识损失下界作为模型上线门禁指标，比平均准确率更一致，能捕捉微小但一致的知识衰减。

  - 若个体事实召回概率波动大，可能提示训练数据覆盖不足或优化目标与知识保留冲突，可在 post-training loss 中加入知识蒸馏或 replay 约束。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：Post-training 可能造成预训练事实知识遗忘，但现有研究要么用聚合准确率掩盖个体事实，要么仅比较两个 checkpoint，无法刻画动态也难区分随机波动。

方法关键点：沿着 post-training 的完整轨迹，对每个事实在中间 checkpoint 上做重复 rollout，估计其 recall probability；分解为潜在概率变化与采样变异性；提出认证的 bits 下界度量知识损失，并可扩展考虑召回波动。

关键结果：个体事实 recall probability 在 post-training 期间大幅反复波动，即使聚合准确率相对稳定；采样变异性单独就能解释很大比例的“消失”和“重现”，因此之前的方法会显著高估持续知识损失；新 bits 下界比现有度量更一致。

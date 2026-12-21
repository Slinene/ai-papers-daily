---
title: 'One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated
  Decision Modes'
title_zh: 一个模型两种速度：自蒸馏推理边际到校准决策模式
authors:
- Wenliang Zhong
- Qi Li
- Kushal Kumar
- Prashant Mathur
- Abhishek Dan
- Rob Barton
affiliations:
- Amazon
arxiv_id: '2612.31084'
url: https://arxiv.org/abs/2612.31084
pdf_url: https://arxiv.org/pdf/2612.31084
published: '2026-12-18'
collected: '2026-12-21'
category: Reasoning
direction: LLM 推理与校准决策双速统一
tags:
- LLM
- self-distillation
- calibration
- multi-view self-consistency
- decision models
one_liner: 用多视角自洽理论从自身 rollout 自蒸馏推理边际，让单一 LLM 兼具推理与低延迟校准决策模式
practical_value: '- 在意图识别、风险评级、内容审核等需要低延迟高 QPS 的 LLM 决策场景，可采用单模型双速部署：在线走 fast decision
  分支，不产生额外 reasoning token；离线用同模型多次 rollout 自蒸馏出 soft label，无需外部大 teacher。

  - 多视角自洽采样可复用：对同一输入从多个角度/模板采样多次，统计答案直方图得到边际分布；正确答案一致、错误答案分散时投票边际更大，能明显提升 fast 输出的置信度与校准度。

  - 蒸馏时保留残差不确定性结构，而不是只取 hard label 或平均概率，有助于获得可阈值化的概率输出，适合风控、定价、广告投放等需要可靠概率的业务。

  - 同模型自蒸馏避免维护独立推理模型和外部标注，工程成本低，适合业务快速迭代。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：LLM 推理能力强，但推理生成额外 token、延迟高，且无法输出可被程序阈值化的概率；现有校准决策模型速度快、能输出概率分布，但缺乏深度思考能力，难以同时兼顾精度与校准。

**方法关键点**：核心是“多视角自洽理论”。单一模型可工作于两种速度：慢速推理模式通过多次 rollout，从多个视角（如代数、反向推导、代入选项）生成答案，得到答案直方图与推理边际；快速决策模式不生成推理 token，直接输出选项概率。作者理论分析应从推理模式向决策模式蒸馏哪些信息，提出自蒸馏 reasoning marginals，同时保留残差不确定性结构，不依赖外部 teacher。

**关键结果**：论文系统实验表明，这种两速设计在无额外推理开销下，同时提升准确率与校准度；多视角投票一致性能为快速校准决策带来显著增益。摘要未给出具体数值，但强调决策模式无需承担推理开销即可获得双重改进。

---
title: Estimating LLM Serving Latency Near and Beyond the Training Data
title_zh: LLM 推理延迟估计：训练数据内外泛化与单次实测校准
authors:
- Yasmin Moslem
- John D. Kelleher
affiliations:
- School of Computer Science & Statistics, Trinity College Dublin
arxiv_id: '2612.25078'
url: https://arxiv.org/abs/2612.25078
pdf_url: https://arxiv.org/pdf/2612.25078
published: '2026-12-14'
collected: '2026-12-17'
category: LLM
direction: LLM 推理性能估计与硬件选型
tags:
- LLM serving
- TPOT prediction
- roofline model
- GPU latency estimation
- benchmark
one_liner: 基于 roofline bound 加学习校正预测 LLM TPOT，系统评估跨 GPU/模型泛化并发布 ServeRoofline 工具
practical_value: '- 做生成式推荐或 LLM Agent 推理的 GPU 选型时，先用公开 GPU/模型规格计算 roofline bound 做初筛，再在目标
  GPU 上跑一条短 TPOT 实测做 affine rescale，可将延迟预估中位误差从约 68% 压到 7% 以下（NVIDIA），成本极低。

  - 如果你的部署形态是 1-2 卡小模型、或使用非常规 attention，直接拿 InferenceX 这类大模型多卡基准训练出的校正会系统性高估约九成；建议补充自有部署形态的延迟数据，加入几百条自采
  runs 后中位误差可从 63% 降到 11.5%。

  - 对 AMD/新硬件，单次实测 rescale 后仍有 21-23% 误差，容量规划需留至少 25% 余量；开源 ServeRoofline 可直接用于候选硬件对比和
  TPOT 预测。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：自托管 open-weight LLM 需要提前为未测量的 GPU/模型做延迟估计，而现有方法在数据分布偏移下的表现不明。

**方法关键点**：用基于公开规格计算的 roofline bound 预测 TPOT，并训练 learned correction 校正该 bound；从 3,286 条 InferenceX runs 中按 GPU、GPU 家族、模型、attention 设计做留出评估；额外测量 11 个 GPU 的 5 个批次盲测数据并发布 ServeRoofline-Bench；考察加入自采数据以及目标 GPU 上单次短跑 rescale 的改进。

**关键结果**：靠近训练数据时，learned 方法中位 TPOT 误差 11.7-12.4%，而 bound 本身为 68.5%。直接迁移 InferenceX 训练的校正到 1-2 卡部署约九成 runs 高估延迟。加入 530 条自采 runs 后，三个完全未见 GPU 上校正中位误差从 63.0% 降至 11.5%。目标 GPU 单次实测 rescale bound 在所有 NVIDIA 盲测中中位误差低于 7%，AMD MI350X 上为 21.7-23.3%。同时发布 ServeRoofline 工具，支持有/无目标 GPU 实测的 TPOT 预测。

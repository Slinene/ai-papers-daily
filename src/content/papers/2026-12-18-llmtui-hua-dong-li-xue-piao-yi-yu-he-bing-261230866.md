---
title: 'Drifting and Merging: The Dynamics of LLM Degeneration'
title_zh: LLM退化动力学：漂移与合并
authors:
- Xin Du
- Shan Yin
- Bin He
affiliations:
- Shanghai Research Institute for Intelligent Autonomous Systems, Tongji University
- University of Electronic Science and Technology of China
arxiv_id: '2612.30866'
url: https://arxiv.org/abs/2612.30866
pdf_url: https://arxiv.org/pdf/2612.30866
published: '2026-12-18'
collected: '2026-12-21'
category: Training
direction: LLM退化动力学与防重复微调
tags:
- LLM degeneration
- repetition
- fine-tuning
- autoregressive dynamics
- collapse time
- long-form generation
one_liner: 用漂移与合并两个时间尺度从提示词预测LLM重复崩溃，微调将崩溃时间延长5.52倍
practical_value: '- Agent长工作流/多轮生成中，可基于prompt提前估计崩溃时间，在接近时触发干预（重置上下文、切换解码策略或早停），避免无效生成。

  - 微调目标：增加不同历史之间的预测差异，即提高τ_merge，可有效推迟重复，可应用于长文案、query扩展、search suggestion等长文本输出场景，且无需额外数据，直接在现有模型上微调即可。

  - 将collapse time作为长文本生成质量监控指标，在线检测生成退化，设置阈值自动回退或调整采样温度。

  - 注意attention temperature的影响：较低温度可能加速merge/退化，可在生成管线中动态调温以延缓崩溃。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：LLM在长序列生成时会逐渐退化为通用、不连贯或重复文本，但退化过程如何随自回归生成展开一直缺乏清晰刻画。

方法：将文本退化组织为两个自回归效应：drifting使生成分布逐步偏离自然语言分布；merging使不同历史条件的预测趋于相似。以持续重复为可明确识别的崩溃形式，定义collapse time。从prompt出发，测量drifting时间τ_drift与merging时间τ_merge，用于预测崩溃时间。

结果：在16个模型、5个语料、5个attention temperature下，基于τ_drift和τ_merge的回归解释了93.8%的崩溃时间方差。基于该分析，提出一个简单微调目标以增大τ_merge，使Llama-3.1-8B的几何平均崩溃时间提升到原来的5.52倍，且无需额外数据。

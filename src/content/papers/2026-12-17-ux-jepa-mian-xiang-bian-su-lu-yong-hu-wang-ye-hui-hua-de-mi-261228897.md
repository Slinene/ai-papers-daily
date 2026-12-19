---
title: 'UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions'
title_zh: UX-JEPA：面向变速率用户网页会话的密集特征与世界建模
authors:
- Nicholas Waltz
- Robbie Coomber
- Marcus Hof
- Alex Lebedev
affiliations:
- PostHog AI Research
arxiv_id: '2612.28897'
url: https://arxiv.org/abs/2612.28897
pdf_url: https://arxiv.org/pdf/2612.28897
published: '2026-12-17'
collected: '2026-12-19'
category: Multimodal
direction: 视觉表示学习 · 网页会话世界模型
tags:
- UX-JEPA
- self-supervised learning
- dense features
- web sessions
- world model
- browser agents
one_liner: 提出 UX-JEPA，用密集原型预测损失和连续时空 RoPE 训练网页会话视觉编码器，在 24 个网页基准上超越通用视觉模型
practical_value: '- 用户行为序列建模：网页会话的密集视觉特征 + 动作条件预测器可得到行为判别性世界模型，适合构建电商 App/网页的用户交互模拟器，用于离线强化学习或策略评估。

  - 处理不规则行为流：连续时空 RoPE 原生支持变速率、事件驱动的用户操作序列，对推荐系统中点击、滚动、停留等非均匀时间间隔的行为序列建模有直接参考价值。

  - 稀疏语义下的表示学习：Dense Prototype-Predictive Loss 能抑制平坦背景主导容量的问题，可迁移到商品主图、广告创意等大量留白或纯背景场景的自监督预训练。

  - 多模态对齐：Patch-aligned Text-embedding Supervision 将文本嵌入与视觉 patch 对齐，可用于截图理解、UI 自动化测试、商品图文一致性校验等业务。'
score: 6
source: arxiv-stat.ML
depth: abstract
---

动机：通用自监督视觉编码器（DINOv3、V-JEPA 2.1）在自然图像/视频上表现强，但用户网页会话记录中语义内容稀疏、背景平坦、视觉变化由用户动作驱动且非周期，导致其难以用于多模态 LLM 的长程 UX 理解。

方法关键点：提出 UX-JEPA，基于联合嵌入预测架构做了四方面适配：用 Dense Prototype-Predictive Loss 替代平滑 L1，避免平坦背景占用模型容量；引入连续时空 RoPE 原生处理变速率会话；使用浅层步进卷积 tokenizer 对 64×64 tiles 编码；加入 Patch-aligned 文本嵌入监督，让视觉特征与界面文本对齐。

关键结果：在 24 个冻结骨干的网页基准上（包含提取、视觉定位、截图转代码、分割、多步 agentic 任务），UX-JEPA 在匹配 token 数下平均超越 V-JEPA 2.1、V-JEPA 2、SigLIP 2、DINOv3。进一步在冻结表示上训练 action-conditioned predictor，得到动作判别性的潜在世界模型，为长程 UX 推理和浏览器智能体迈出一步。

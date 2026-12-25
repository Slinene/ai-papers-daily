---
title: 'SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language
  Models'
title_zh: SingVL：在视觉语言模型中强化并统一专家能力
authors:
- SingVL Team
- Yichen Bai
- Jialun Cai
- Zhihao Chen
- Liangbo He
- Yan Hong
- Lan Li
- Siyuan Li
- Wei Li
- Yan Li
affiliations:
- AI Security Lab, Ant Group
arxiv_id: '2612.33738'
url: https://arxiv.org/abs/2612.33738
pdf_url: https://arxiv.org/pdf/2612.33738
published: '2026-12-19'
collected: '2026-12-25'
category: Multimodal
direction: 多模态专家能力强化与统一训练
tags:
- Vision-Language Model
- Specialist Distillation
- On-policy Distillation
- Multimodal
- Rule-guided Assessment
- Content Safety
one_liner: 通过四阶段构建循环统一多模态模型，在保持通用能力的同时强化并整合感知、推理、认知专家能力
practical_value: '- 多教师 on-policy distillation + task-routed data 适合把多个审核/理解专家模型蒸馏进一个线上
  VLM，避免直接合并专家权重；电商商品图文合规、广告素材审核可直接复用，兼顾专项能力和通用能力保持。

  - 规则引导 fast-slow 协同评估：快判断处理简单规则，慢证据分析处理复杂 case，面向高并发内容审核和广告投放策略较实用；RI-Mask 在隔离规则分支间共享内容计算，可降低多规则推理延迟。

  - 安全 refusal calibration + safety continual pre-training：若做 UGC/电商内容安全的统一多模态审核模型，可加入安全知识预训练和拒答校准，减少误伤同时提升风险识别。

  - 107 个评测配置分 Public General / Public Safety / In-House Specialist / End-to-End Content
  Moderation，可参考其把专项集与端到端集分开定位能力缺口，构建多模态业务模型评测体系。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：多模态模型常通用能力尚可，但局部感知、时序推理、扰动文本识别、领域知识应用等专项能力弱，且分开提升难以融合到单一模型。

方法：四阶段构建循环。8 条专家轨道定向解题产生监督源；专家增强 SFT 用 demonstrations 对齐共享任务行为、缩小 expert-student 差距；MOPD 多教师在策略蒸馏，用 task-routed data 和教师分布监督 student 生成轨迹，以通用能力保持为导向而非合并专家权重；多维评估与归因定位错误驱动迭代。统一模型支持规则引导 fast-slow 协同评估，RI-Mask 在隔离规则分支间共享内容计算以加速多规则推理。内容安全作为应用加入拒绝校准和安全知识持续预训练，形成六阶段适配。

结果：覆盖 107 个评测配置，分 Public General、Public Safety、In-House Specialist、End-to-End Content Moderation 四类；最终 SingVL 在四类均值均超过基础模型。

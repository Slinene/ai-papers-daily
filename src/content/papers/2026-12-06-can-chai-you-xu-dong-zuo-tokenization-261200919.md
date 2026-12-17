---
title: Residual Ordered Action Tokenization
title_zh: 残差有序动作Tokenization
authors:
- Kai Zhao
- Zhixing Yang
- Qihua Wu
- Yaying Lei
- Pudu He
- Haoran Jiang
- Enquan Yang
- Wubang Yuan
- Deng-Ping Fan
- Dan Zeng
affiliations:
- Shanghai University, Shanghai, China
- Nankai University, Tianjin, China
arxiv_id: '2612.00919'
url: https://arxiv.org/abs/2612.00919
pdf_url: https://arxiv.org/pdf/2612.00919
published: '2026-12-06'
collected: '2026-12-17'
category: Other
direction: 机器人 VLA 动作 tokenization 残差量化
tags:
- Action Tokenization
- Residual Quantization
- Vision-Language-Action
- Autoregressive Policy
- Robotic Learning
- Ordered Tokenization
one_liner: 提出ROAT，用仿射残差量化与交错对建模在不扩词表下提升动作重建精度与策略成功率
practical_value: '- 连续特征离散化：若要把价格、时长、坐标等连续值转成 token 喂给自回归 LLM，可借鉴 coarse-to-fine 残差量化——第一层粗码本量化，后续层只量化残差，避免扩词表带来的预测难度，同时保留细粒度信息。

  - 有序前缀解码：对于需要流式输出或中途截断的场景（如搜索补全、推荐理由生成），可让 token 按重要性排序，使前 k 个 token 已能给出粗粒度结果，支持
  anytime inference。

  - 交错对建模：在保持自回归前缀解码的前提下，对相邻 token 成对建模，捕捉局部依赖，可迁移到 query 生成或序列推荐中需要成对约束的任务。

  - 工程上 ROAT 参数和计算开销几乎可忽略，适合线上实时推理，可作为连续特征 tokenizer 的低成本升级方案。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：VLA 模型的自回归策略依赖动作 tokenization 将连续控制转为离散 token。现有方法通常需完整序列才能解码，OAT 虽支持渐进解码和 anytime inference，但单阶段有限标量量化会丢失动作细节；直接扩大词表又会增加预测难度、损害策略性能。

**方法关键点**：提出 ROAT，包含两个设计：① Affine Residual Quantization——在粗量化基础上学习残差并再次量化，以细化动作表示，不扩大词表；② Interleaved Pair Modeling——将相邻 token 交错成对建模，在保留自回归前缀解码能力的同时捕捉 token 间依赖。两者结合提升重建保真度，且保持灵活生成。

**关键结果**：在四个仿真基准和两个物理操作任务上，ROAT 重建误差更低，任务成功率优于现有 baseline；仿真平均成功率比 OAT 高 9.5 个百分点，且参数与计算开销可忽略。

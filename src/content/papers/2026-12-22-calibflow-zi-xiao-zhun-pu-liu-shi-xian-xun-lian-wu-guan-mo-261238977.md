---
title: 'CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging'
title_zh: CalibFlow：自校准谱流实现训练无关模型合并
authors:
- Yan Hong
- Ziheng Peng
- Yujie Zhou
- Zhihao Chen
- Jun Lan
- Huijia Zhu
- Weiqiang Wang
- Jianfu Zhang
affiliations:
- Ant Group
- Gaoling School of Artificial Intelligence, Renmin University of China
- Shanghai Jiao Tong University
arxiv_id: '2612.38977'
url: https://arxiv.org/abs/2612.38977
pdf_url: https://arxiv.org/pdf/2612.38977
published: '2026-12-22'
collected: '2026-12-27'
category: Training
direction: 训练无关模型合并 · 谱流
tags:
- model merging
- training-free
- spectral flow
- alignment-adaptive
- multi-expert fusion
one_liner: CalibFlow 用权重代理与提示激活对齐，以宽度归一化谱流融合 4-16 个专家模型，无需微调
practical_value: '- 若业务需要合并多个领域专家模型（如品类推荐、搜索意图识别、广告文案生成）以降低部署成本，可借鉴 CalibFlow 的免训练合并思路：用权重差作为代理，再用少量无标注
  prompt activations 做对齐校准，避免单纯权重平均在域重叠时失效。

  - 加入 Base 作为 zero-target 边界域，在通用 prompt 上约束更新，能保留基座通用能力，适合合并垂直专家后仍需保证通用推荐/搜索质量的场景。

  - 宽度归一化 finite-time spectral flow 可限制弱约束方向漂移，工程上可作为合并过程的正则化 trick；restarted second
  pass 对首次 pilot error 大的专家赋更高权重，类似难例加权，可迁移到多专家融合的迭代合并流程。

  - 该方法无需任务特定超参重调，适合有多个 expert checkpoints 需快速集成到线上服务的场景，节省 GPU 与部署成本。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**
专家模型共享预训练基座，权重更新只揭示“改了什么”，却不知道哪些输入依赖这些变化。朴素参数平均和仅权重目标在专家更新跨域重叠、范数差异大时性能下降；仅激活回归又可能沿采样不足方向放大漂移。

**方法关键点**
CalibFlow 结合权重代理与 prompt activations，通过对齐自适应混合确定每个专家应被匹配的位置；可将基座模型作为零目标边界域，在无标注通用 prompt 上约束，保留 Base 的泛化能力。宽度归一化的有限时间谱流在联合核上保护 Base，并限制弱约束方向漂移；重启第二遍从同一更新出发，对首次 pilot error 更大的专家赋更高权重，强化较难吸收的专家。

**结果**
在 4 个预训练基座模型、两个架构族、4-16 个专家合并设置中，CalibFlow 在通用能力保持和专家能力吸收上均优于竞争基线，且无需任务特定超参重调。

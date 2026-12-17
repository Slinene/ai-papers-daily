---
title: 'MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal
  Contrastive On-Policy Self-Distillation'
title_zh: MinCPSD：以最小对比在线自蒸馏将黑盒推理模型蒸馏为思维模型
authors:
- Jiahui Li
- Chenxu Zhang
- Jin Lu
- Fei Dou
affiliations:
- University of Georgia
- Imperial College London
arxiv_id: '2612.17933'
url: https://arxiv.org/abs/2612.17933
pdf_url: https://arxiv.org/pdf/2612.17933
published: '2026-12-10'
collected: '2026-12-17'
category: Training
direction: 推理模型黑盒蒸馏 · 在线自蒸馏
tags:
- black-box distillation
- on-policy self-distillation
- reasoning model
- trajectory-level feedback
- contrastive calibration
- LLM
one_liner: 将黑盒教师变为轨迹级诊断器，用非剧透提示与安慰剂校准的在线自蒸馏提升推理模型
practical_value: '- 在电商/Agent 场景中，可把 GPT-4/Claude 等黑盒模型从“给最终答案”改为“诊断失败轨迹”：定位最早错误步骤（计算错
  vs 方法死路），输出几句非剧透纠偏提示；这比直接 SFT 完整答案更贴合学生自身推理分布，避免 off-policy 崩坏。

  - 在线自蒸馏的工程实现：冻结学生副本，条件在诊断提示上生成自学教师轨迹，再对不带提示的学生 rollout 做蒸馏；用同题安慰剂提示做对照校准时，能剥离 prompt
  带来的分布偏移，适合作为 Agent 多步推理/工具调用的稳定训练 trick。

  - 迭代多轮可逐步提升 pass@k：4B/8B 小模型无需教师 logits，仅通过黑盒文本反馈即可从全错提升到部分做对，适合在标注昂贵、但有强模型 API
  的推荐/搜索 Agent 工作流中做数据飞轮。

  - 注意：该工作主要在数学/代码推理，迁移到推荐解释生成或 query 改写时，需要把“错误步骤”定义改成业务任务上的轨迹失败点，并验证诊断提示的稀疏性。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：最强推理模型通常只提供黑盒文本接口，无 logits 也无思维链。常规蒸馏让学生在教师生成文本上做 off-policy 模仿，会破坏学生自身逐步推理；而完整解法的 on-policy self-distillation 又与学生失败轨迹距离过远。

**方法**：MinCPSD 把黑盒教师用作轨迹级诊断器：读取学生失败思维链，定位最早偏离点——计算错误找最早错误步骤，方法错误找最早陷入死胡同的决策——再写几句不剧透的纠偏提示。冻结学生副本，以该提示为条件生成自学教师；对同一问题加安慰剂提示做校准，消除 prompt 引入的分布偏移，然后对无提示的学生 rollout 做对比式在线自蒸馏。

**结果**：在 AIME 与 HMMT 上，Qwen3-4B thinking 无干预四次全部失败；一轮 MinCPSD 将 pass@4 从 2（强制作答）提至 13/41，Qwen3-8B 从 6 提至 14/41；SFT 崩坏，完整解法 OPSD 仅 5/41 和 11/41。多轮后最高达 17/41 和 20/41，并在四个 LiveCodeBench 设置中三个领先。

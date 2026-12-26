---
title: What Drives On-Policy Self-Distillation? From Privileged Information to Epistemic
  Contrast
title_zh: 什么驱动在线策略自蒸馏：从特权信息到认知对比
authors:
- Yongkang Yang
- Zhezheng Hao
- Jiarui Yu
- Hong Wang
- Lixin Liu
- Qiang Lin
- Xiaoyun Liang
- Hande Dong
affiliations:
- Tencent, WorkBuddy Team
- Zhejiang University
- Tsinghua University
arxiv_id: '2612.40749'
url: https://arxiv.org/abs/2612.40749
pdf_url: https://arxiv.org/pdf/2612.40749
published: '2026-12-23'
collected: '2026-12-26'
category: Training
direction: 训练 · 自蒸馏推理增强
tags:
- On-Policy Self-Distillation
- Epistemic Contrast
- Reasoning
- Self-Distillation
- LLM Training
one_liner: 发现反思对比而非解答内容决定OPSD效果，提出EpiC用冻结模型上下文化对比形成静态目标，无需参考解与验证器，显著提升推理
practical_value: '- 在生成式推荐/query改写任务中，若用自蒸馏提升小模型生成质量，不必强依赖参考文案或奖励模型：可让冻结大模型在“详细思考
  prompt”和“直接回答 prompt”下生成两个分布，用其对比结果作为软标签蒸馏小模型，降低外部标注与验证成本。

  - Epistemic Contrast Law 可指导蒸馏数据与教师选择：训练前用少量样本评估教师和学生的“反思差距”（例如是否自发多步推理），差距过小或过大都可能限制收益，优先蒸馏高反思差异的样本/任务。

  - 静态目标设计避免迭代训练中的 teacher/student 分布漂移，工程上可预先计算冻结模型的 deliberative/direct 输出并缓存，训练时只做
  KL/FD 等知识蒸馏，显著降低训练开销与不稳定性，适合线上快速迭代。

  - 跨模式蒸馏（thinking→non-thinking）可用于压缩推理型模型到低延迟生成场景（如搜索 query 改写、广告文案生成），在保持推理能力的同时减少显式
  CoT 带来的首 token 延迟。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：On-Policy Self-Distillation (OPSD) 利用参考解、环境反馈等特权上下文提升 LLM 推理，但近期研究发现效果不稳定，甚至可能退化。作者系统研究不同特权上下文对训练的影响，试图揭示 OPSD 的底层机制。

方法关键点：
- 发现 Epistemic Contrast Law：训练前教师与学生之间“反思水平”的差异能强烈预测学生训练后的表现，说明反思对比而非解答内容决定 OPSD 有效性；单上下文蒸馏性能受限于教师。
- 提出 Epistemic Contrastive Self-Distillation (EpiC)：对比冻结模型在 deliberative 与 direct 两种上下文下的输出，构造静态蒸馏目标，无需参考解或验证器。
- 理论分析表明 EpiC 在统一优化框架下保持严格凸性，具有超越单一教师的唯一最优解，且 closed-form 目标避免迭代排斥漂移。

关键结果：在 6 个模型、3 个家族、4 种设置共 14 个配置上，EpiC 一致优于基线与标准 OPSD；跨模式蒸馏在竞赛数学上超过原生思维基线，并泛化到多个推理域。

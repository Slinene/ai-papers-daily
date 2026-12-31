---
title: 'Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task
  Adaptation'
title_zh: Meta-Rubrics：部署时从少量交互中发现评分准则以高效适应任务
authors:
- Anikait Singh
- Chelsea Finn
- Aviral Kumar
- Rémi Munos
affiliations:
- Meta Superintelligence Labs
- Stanford University
- Carnegie Mellon University
arxiv_id: '2612.49083'
url: https://arxiv.org/abs/2612.49083
pdf_url: https://arxiv.org/pdf/2612.49083
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 奖励发现与元学习推断
tags:
- reward discovery
- LLM judge
- rubric learning
- test-time adaptation
- meta-learning
- reinforcement learning
one_liner: 从少样本交互中推断自然语言 rubric 作为 reward，放大验证-生成 gap 实现测试时适应
practical_value: '- 在没有明确评估器的开放任务（如广告文案生成、商品描述优化、搜索 query 改写效果评估）中，可以用少量用户历史交互/标注作为
  support set，先让 LLM 生成一条任务专属的自然语言 rubric，再让 judge 按 rubric 打分，充当可解释的 proxy reward；这比直接训练一个黑盒
  reward model 更少样本、更可调试。

  - 如果候选生成池存在明显的策略单一性（比如广告文案总是模板化），可以借鉴论文的 candidate augmentation：先用 base policy 生成若干“策略抽象”，再按每种策略生成候选，形成多样化候选池；这能显著提高
  rubric 对真实奖励排序的恢复能力（实验中 Spearman 从 0.42 提升到 0.63），也适用于搜索推荐中的多样性评估。

  - 对于需要轻量在线适应的推荐/搜索策略，可以复用“rubric 推断 + LoRA + KL 约束”的组合：用推断出的 rubric reward 对一个小型
  LoRA adapter 做几步 GRPO 更新，而不是直接更新大模型；论文显示这种正则化 RL 能把 oracle reward 从 0.31 提到 0.38，且高于直接使用未训练
  LLM judge 或 RLER。

  - 当业务中缺少细粒度标注但只有最后的行为反馈（点击、转化）时，可以把每个用户/商品类目看作一个 task，用其历史行为构造 support set，运行 Meta-Rubrics
  生成针对该 task 的评估标准；这比统一使用全局 LLM judge 更符合个性化判定的需求。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

## 动机
LLM agent 越来越多地部署在开放环境中，任务目标不明确、缺乏任务特定评估器。RL 和推理时搜索在数学/代码等可验证领域有效，依赖“验证-生成(VG) gap”：检查比生成容易。但开放任务中这一 gap 不天然存在，因为验证器必须先推断什么是成功。作者提出：能否在部署时用少量环境交互构造/放大 VG gap，并用它辅助策略适应？

## 方法关键点
- 将奖励发现形式化为元学习问题：给定一个小 support set（demonstrations 或 reward-labeled trajectories），推断任务特定的奖励函数，表示为自然语言 rubric。
- 框架由两部分组成：rubric generator 从 support set 生成评价标准；LLM judge 使用该 rubric 对候选轨迹打分并给出 criterion-level 反馈。
- 训练时使用 branched rollouts（8 rubrics × 8 judgments）联合优化 generator 和 judge，通过 RL 使预测分数恢复 oracle reward 在 held-out query 上的排序。默认 reward 为 harmonic best-of-n，强调相对排序和密集信用分配。
- 提出 candidate augmentation：先用 base policy 生成多个策略抽象，再按每个抽象生成候选，增加候选池多样性，缓解虚假相关，提高 rubric 泛化。
- 部署时两种用途：Best-of-N 测试时推理，或作为 proxy reward 进行带 KL 约束、LoRA 限容的轻量 RL 策略优化。

## 关键实验
- 任务：Amazon Reviews 用户模拟（HumanLM，扩展多品类，2k 训练用户/100 测试用户）和数据策展（从 Nemotron Cascade 中挑选数据微调 SmolLM2 以提升 MMLU 子集性能）。
- 对比基线：ICL、Self-Refine、RSA、Feedback Descent、LLM Rubric Judge、BT/CE reward model、Semantic Maj@k、Oracle。
- 核心数字：测试时推理上 Meta-Rubrics 在所有 k≥2 取得最高非 oracle 分数；Amazon Reviews 在 k=32 时捕获 30% oracle headroom，加入 candidate augmentation 后提升至 42%。Data Curation 在 k=32 时达到 0.92 归一化奖励，oracle 为 1.00。
- 奖励恢复：Data Curation Spearman 0.67 vs support-conditioned LLM judge 0.05；Reviews 上标准候选池 0.42，augmented pool 0.63。
- LoRA+GRPO 策略优化：Meta-Rubrics 使 oracle reward 从初始 0.31 提升到 0.38，高于 RLER(0.35) 和 Rubric Dropout(0.34)，但低于直接优化 oracle(0.43)。

## 最值得记住的一句话
在开放环境中，不应只把环境交互用于直接策略适应，而应先用它推断“什么是好”（reward/rubric），再用这个可解释的奖励载体引导推理时搜索或轻量 RL，从而放大原本不存在的 verification-generation gap。

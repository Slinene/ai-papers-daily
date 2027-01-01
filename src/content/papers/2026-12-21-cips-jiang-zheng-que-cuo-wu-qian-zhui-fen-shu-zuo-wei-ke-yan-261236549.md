---
title: 'CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable
  Rewards'
title_zh: CIPS：将正确-错误前缀分数作为可验证奖励强化学习的基线
authors:
- Alexander Weers
- Daniel Rueckert
- Martin J. Menten
affiliations:
- Technical University of Munich
- Munich Center for Machine Learning
- Imperial College London
arxiv_id: '2612.36549'
url: https://arxiv.org/abs/2612.36549
pdf_url: https://arxiv.org/pdf/2612.36549
published: '2026-12-21'
collected: '2027-01-01'
category: Training
direction: RLVR 前缀级基线改进
tags:
- RLVR
- credit assignment
- prefix baseline
- GRPO
- reasoning
- LLM
one_liner: 提出 CIPS 前缀评分，用同组错误答案似然做对照，为 RLVR 提供无额外 rollout 的密集信用分配。
practical_value: '- 在训练电商/Agent 的 LLM 策略时，若只有最终 verifiable reward（下单、点击、任务完成、答案正确），可把
  CIPS 作为 prefix-dependent baseline：对同一 prompt 的一组 rollout，用正确与错误轨迹在各 prefix 上的 likelihood
  差来估计 token/step 级信用，不训练 reward model、不加采样成本。

  - 对 query 改写、搜索词推荐、商品标题/文案生成等任务，CIPS 能控制结尾格式和语法带来的虚假 credit；训练时把同组错误样本当对照，只奖励那些真正提升“正确轨迹相对错误轨迹概率”的中间步骤，适合缺少
  process reward 的场景。

  - 工程实现：在 GRPO/RLVR 中把 group mean baseline 替换为 CIPS 即可；论文经验表明同等性能可减少约 25% 训练步数，适合大模型多任务推理/Agent
  策略的训练效率优化。

  - 注意适用范围：需要每个 rollout group 内有可验证的正负样本；否则错误轨迹似然对照不稳定。可对难 prompt 设置更大组大小，或复用失败样本构造对照。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：RLVR 的序列级 reward 太粗，无法精细分配 credit；直接用正确答案 prefix likelihood 虽然便宜，但会受 spurious context 和 answer syntax 干扰，不能纯化推理进展信号。

方法关键点：CIPS 使用同一 rollout group 中 plausible incorrect answers 的 likelihood 作为 control。只有当某个 prefix 提高 correct answers 相对 incorrect answers 的 likelihood 时，才认为该 prefix 构成了进展。CIPS 对 spurious prefix content 鲁棒，同时保留 group-mean baseline 的 prompt 难度信息，并能区分 group 内不同 rollout 以及推理轨迹上的进展。用 CIPS 作为 prefix-dependent baseline 取代 group mean，不需要 learned reward model，也不需要额外 rollout。

关键结果：在多个模型规模、两个模型家族和多个 reasoning tasks 上，CIPS 一致优于 outcome-only training 和已有 dense-credit 方法；在 step time 基本不变的情况下，以约 25% 更短训练时间达到 Dr. GRPO 的最终性能。代码已开源。

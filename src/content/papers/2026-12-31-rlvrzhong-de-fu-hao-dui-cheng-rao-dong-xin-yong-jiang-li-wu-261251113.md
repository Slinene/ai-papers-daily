---
title: 'Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict
  Reasoning Without CoT Grading'
title_zh: RLVR中的符号对称扰动信用：奖励无关中性及无CoT打分的冲突推理
authors:
- Ziyang Xu
- Haitian Zhong
- Hao Zhou
- Hao Qin
- Chenhan Jin
- Shengze Xu
- Tieyong Zeng
affiliations:
- Department of Mathematics, The Chinese University of Hong Kong, Hong Kong, China
- New Laboratory of Pattern Recognition (NLPR), State Key Laboratory of Multimodal
  Artificial Intelligence Systems (MAIS), Institute of Automation, Chinese Academy
  of Sciences, Beijing, China
- Zhongguancun Academy, Beijing, China
- Institute for Advanced Study, Beijing Normal-Hong Kong Baptist University, Zhuhai,
  China
- School of Mathematics and Statistics, Guangzhou Nanfang College, Guangzhou, China
arxiv_id: '2612.51113'
url: https://arxiv.org/abs/2612.51113
pdf_url: https://arxiv.org/pdf/2612.51113
published: '2026-12-31'
collected: '2027-01-01'
category: Training
direction: 强化学习训练 · 扰动信用分配
tags:
- RLVR
- GRPO
- sign symmetry
- premise perturbation
- credit assignment
- reasoning
one_liner: 证明符号对称性是优势中性的充要条件，并提出Premise-Lift RLVR，以一次冻结参考扰动实现无CoT打分的稳健信用分配
practical_value: '- 在生成式推荐、搜索query改写或Agent策略的RLVR微调（如GRPO/Dr.GRPO）中，可对同一prompt构造扰动版本（同义改写、属性微调）作为正负样本，通过frozen
  reference model获得符号对称的信用信号，无需额外奖励模型或中间步骤标注，降低工程复杂度。

  - 统一信用分配易导致负样本熵爆炸，业务数据中正负样本天然不对称时，可借鉴sign-symmetric credit设计，对outcome-independent
  reward场景消除条件优势偏差，提升训练稳定性。

  - 论文显示meaning-preserving edits（不改变语义的扰动）已捕获大部分收益，说明低成本数据增强（同义改写、属性替换）可有效提升模型对扰动的鲁棒性，无需改变标签即可获得增益。

  - off-policy PPO clipping会破坏sign symmetry，在离线RLHF/RLVR场景（如从日志数据学习推荐策略）中需谨慎使用clipping，或改用on-policy估计以避免信用分配偏差。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

动机：Outcome-supervised RLVR虽能提升推理能力，但uniform credit在扰动前提下将prompt-coupled steps与boilerplate混淆，并触发负样本熵爆炸；CoT grading存在被混淆的风险。

方法关键点：
- 证明Zero-Reward-Free-Bias Theorem：在outcome-independent rewards下，sign symmetry是条件优势中性的充要条件，且给出零期望pre-optimizer on-policy gradient；off-policy PPO clipping会破坏对称性，暴露150×/158×不对称噪声KL blowups。
- 提出sign-symmetric frozen-reference perturbation credit，以premise edits实例化为Premise-Lift RLVR：对未标注编辑做一次frozen-reference pass，无需CoT grading、rollouts或额外权重。

结果：在4个4B-8B模型上共44次运行，Premise-Lift在Qwen3-8B上复现+6.4 pp（vs. Dr.GRPO），超过GRPO及所有对照；Qwen3-4B上+13.4 pp（vs. Dr.GRPO）；在Llama-3.1-8B/Qwen2.5-7B上增益适中。Meaning-preserving edits贡献+7.4 pp主增益；semantic flips与frozen anchoring带来方向性增益。

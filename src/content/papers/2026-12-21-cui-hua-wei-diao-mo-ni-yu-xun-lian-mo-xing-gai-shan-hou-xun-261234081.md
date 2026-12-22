---
title: 'Catalyzed Finetuning: Simulating Pretrained Models Improves Continual Learning
  for Post-Trained Models'
title_zh: 催化微调：模拟预训练模型改善后训练模型持续学习
authors:
- Chen Henry Wu
- Arnav Chavan
- Aditi Raghunathan
affiliations:
- Carnegie Mellon University
- UC Berkeley
arxiv_id: '2612.34081'
url: https://arxiv.org/abs/2612.34081
pdf_url: https://arxiv.org/pdf/2612.34081
published: '2026-12-21'
collected: '2026-12-22'
category: Training
direction: 后训练模型持续学习 · 催化微调
tags:
- catalyzed finetuning
- continual learning
- model merging
- post-training
- forgetting
- finetunability
one_liner: 提出催化微调，用模拟预训练模型隔离新任务更新，避免遗忘并提升新任务学习
practical_value: '- **可迁移到业务模型持续更新**：电商推荐/广告文案生成/Agent策略模型在后训练（如RLHF、对齐）后需要增量学习新类目、新规范、新任务时，可尝试催化微调：先用少量预训练数据在线上模型副本上模拟一个“预训练”起点，再在新任务数据上微调该副本，最终只将第二次更新的差值叠加回线上模型，避免直接微调带来的遗忘。

  - **参数差值移植是一种轻量正则**：θ = θ_post + λ(θ_sim-ft - θ_sim) 的形式与 model merging 兼容，可作为一种低成本的持续更新策略，无需维护真实预训练模型或重放大量历史数据，工程上只需额外保存一个模型副本做两次微调。

  - **新任务学习应借助后训练能力而非从头学**：论文发现持续学习的关键不仅是防止遗忘，更是有效利用 post-trained 能力学习新任务。在业务中，对已对齐/已优化的模型做新任务微调时，可考虑先“去微调”模拟一个未对齐状态，让新任务梯度从该状态出发，能更好地继承已有能力。

  - **适用于无法获取原始预训练数据的场景**：若企业只有后训练模型而无法访问原始预训练数据，催化微调不需要真实预训练模型，只需少量预训练分布数据即可模拟，降低了持续学习门槛。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

动机：后训练模型在持续学习新任务时容易遗忘已对齐的能力，现有方法如模型合并、重放、KL正则要么需要真实预训练模型，要么效果有限。

方法关键点：催化微调分三步：①在 post-trained 模型 θ_post 上用预训练数据微调，模拟一个“预训练”模型 θ_sim；②在新任务数据上微调 θ_sim 得到 θ_sim-ft；③仅将第二次微调的更新差值加权移植回原模型：θ = θ_post + λ(θ_sim-ft - θ_sim)。预训练数据只影响新任务微调的学习轨迹，不直接写入更新，类似催化剂。该方法无需真实预训练模型，与 grafting 形式相同但更通用。

关键结果：在四个持续学习任务（证明生成、硬数学、科学推理、信念对齐）上，催化微调显著优于模型合并、重放、KL正则和 grafting。相比各任务最强基线，新任务增益提高 1.4× 到 3.8×，且不损害后训练任务表现。进一步分析表明，持续学习不仅需要避免遗忘，更需要通过利用后训练能力更有效地学习新任务，这为提升 post-trained 模型的可微调性提供了新视角。

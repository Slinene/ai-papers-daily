---
title: 'What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving
  Large Multimodal Models'
title_zh: 可信与可学分离：自我进化大模型的 grounded 学习课程
authors:
- Ritesh Thawkar
- Sara Ghaboura
- Omkar Thawakar
- Salman Khan
- Fahad Shahbaz Khan
- Jorma Laaksonen
- Rao Muhammad Anwer
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence, UAE
- Linköping University, Sweden
- Aalto University, Finland
arxiv_id: '2612.29446'
url: https://arxiv.org/abs/2612.29446
pdf_url: https://arxiv.org/pdf/2612.29446
published: '2026-12-17'
collected: '2026-12-20'
category: Training
direction: 自我进化多模态训练 · 视觉 grounding
tags:
- Self-Evolving
- Multimodal
- Curriculum Learning
- Visual Grounding
- Bias Mitigation
- Proposer-Solver
one_liner: 用视觉证据替代共识标签，分离信任与学习，缓解自我进化中的 Proposer/Solver 偏见
practical_value: '- 在自训练/自我进化管线中，避免直接用模型自身共识（多数投票）作为伪标签；可引入独立、冻结的验证器（如商品属性检测器、实体识别器）来筛选候选并构建支持集，减少系统性偏差的放大。

  - 针对自动 query 生成、文案生成或话题推荐，借鉴 Proposer/Solver 分离与 credit 机制：只有当生成的内容推动下游任务在独立 probe
  数据上真实提升时才给予奖励，避免奖励高频但无效的生成。

  - 用多组 trial updates 在独立 holdout 上评估生成器贡献，类似推荐中的离线 A/B 或 explore/exploit，防止生成器和求解器同向偏差。

  - 在多模态商品理解（商品图与描述匹配、属性校验）中，优先 grounding 到可验证的视觉证据（属性、类别、对象），比用模型自身判断更可靠。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：自我进化多模态模型中，Proposer 从视觉输入生成问题，Solver 多数答案被当作自生成“黄金标签”，但存在两类偏差：Proposer 偏好无效或无用任务，Solver 共识强化共同错误。在 POPE 和 HallusionBench 上，一致错误占错误多数答案的 14.5% 到 76.7%。

**方法关键点**：提出 grounded learning curriculum，分离“信任”与“学习”。冻结的检测器将候选问题基于视觉证据进行 grounding，构造 supported answer sets 取代 Solver 共识；Solver 从整个支持集学习，而 Proposer 只有在匹配的 trial updates 使 Solver 在独立 probe images 上取得更大进步时才获得信用。全程不使用任务特定 QA 标签、教师模型或答案裁判，保持自我进化设定但将信号 grounded 在视觉证据上。

**关键结果**：在 11 个标准基准上，Qwen3.5-9B 平均准确率从 75.58% 提升到 78.61%，最大提升在 CV-Bench (+4.85) 和 MMBench (+4.80)；Qwen2.5-VL-7B 和 Qwen3-VL-8B 分别提升 +2.88 和 +2.60。证据 grounded 目标比多数投票目标高 2.43 点，学习的 Proposer 比冻结 Proposer 额外提升 1.30 点。

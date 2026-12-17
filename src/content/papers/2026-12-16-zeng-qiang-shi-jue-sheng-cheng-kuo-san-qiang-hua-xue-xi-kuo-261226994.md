---
title: 'Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling
  Diffusion Reinforcement Learning'
title_zh: 增强视觉生成：扩散强化学习扩展的观察、洞见与配方
authors:
- Zhenglin Wan
- Jiayu Chen
- Weijia Mao
- Pengfei Zhou
- Wangbo Zhao
- Fangyuan Kong
- Pengfei Wan
- Kun Gai
- Yang You
affiliations:
- National University of Singapore
- Kling AI
- The Hong Kong University of Science and Technology
arxiv_id: '2612.26994'
url: https://arxiv.org/abs/2612.26994
pdf_url: https://arxiv.org/pdf/2612.26994
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: 扩散模型强化学习训练优化
tags:
- diffusion RL
- Flow-GRPO
- training efficiency
- visual generation
- post-training
one_liner: 统一扩散RL范式，提出高效训练方案与实用配方
practical_value: '- 在生成式推荐/创意生成中，可借鉴其减少扩散步数的训练思路：用更少 denoising timesteps 做 RL 微调，显著降低训练和推理成本，同时保持生成质量，适合线上延迟敏感场景。

  - 三种 RL 范式（reverse / forward / mixed）的机制分析和权衡结论，可用于指导业务中选择合适的优化目标：例如 reward 信号稀疏时优先
  forward-process RL，需要精细控制时用 reverse-process。

  - 论文给出的超参数调优配方和稳定性训练技巧（如 Flow-GRPO-Fast 的实现细节）可直接迁移到电商文案生成、广告创意优化等基于扩散模型的生成任务中，减少调参人力。

  - 将奖励模型与生成过程解耦、先用少量步数预训练再 RL 微调的策略，可复用到搜索 query 生成或推荐理由生成等场景，提升训练稳定性。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

## 动机
扩散模型强化学习（diffusion RL）在视觉生成中展现出超越预训练的能力，但扩展训练面临效率低、稳定性差、超参数敏感等问题。现有算法进展迅速，却缺乏对效率、稳定性和可扩展性的系统性理解。

## 方法关键点
- 以连续时间与空间中的策略优化为统一视角，揭示反向过程、前向过程和混合前向-反向三种 RL 范式的底层机制、局限与设计权衡。
- 基于一系列反直觉实验观察，提出通用心智模型，指导算法设计。
- 形式化 **Flow-GRPO-Fast**，并引入 **DiffusionART-Flash**，在显著减少 timesteps 的情况下训练，提升效率而不牺牲生成质量。
- 总结出适用于算法设计、超参数调优和大规模后训练的实用配方，并应用于 MiniMax-H3 的训练。

## 关键结果
在更少采样步数下实现了高效训练，生成质量不下降；提供的训练配方已用于 MiniMax-H3，验证了方法的工业可扩展性。

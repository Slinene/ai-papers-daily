---
title: Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning
title_zh: 面向超长程 Agent 强化学习的聚焦信用分配
authors:
- Shengda Fan
- Zihao Tang
- Shengze Huang
- Murong Ma
- Haizhen Huang
- Weiwei Deng
- Yeyun Gong
- Jian Jiao
- Yankai Lin
affiliations:
- Renmin University of China
- Microsoft
- Zhejiang University
- National University of Singapore
arxiv_id: '2612.37570'
url: https://arxiv.org/abs/2612.37570
pdf_url: https://arxiv.org/pdf/2612.37570
published: '2026-12-22'
collected: '2026-12-23'
category: Agent
direction: Agent 长程 RL 信用分配与过程监督
tags:
- credit assignment
- GRPO
- long-horizon agents
- process supervision
- deep research
- RLVR
one_liner: 提出 FocalRL，用 LLM 定位关键错误并生成修复 rubric，在共享前缀上做短程局部 rollout，为长程 Agent RL 提供密集信用分配
practical_value: '- 长程多轮 Agent（电商导购、搜索、客服、任务规划）用 GRPO 训练时，trajectory-level advantage
  会淹没关键决策。可借鉴 FocalRL 的局部修复：用 LLM 或规则定位失败轨迹中“价值骤降”的节点，回滚到该节点前上下文，从共享前缀采样短 continuation，并用
  rubric 打分（0/0.5/1），再与 full rollout 分组归一化更新。这样能显著提升奖励密度，且不依赖重复状态。

  - 对没有最终答案的中间过程，可设计“避免错误 + 重定向”的二元 rubric，把主观过程监督转成可验证的局部子问题；论文中 rubric 使 process
  reward 与最终结果的 AUC 从 0.60 提升到 0.71。在电商推荐/搜索 Agent 中可对“选错 query、类目、属性”设置修复 rubric。

  - 成本控制：用小模型同时做 locator + PRM 也能带来收益，总成本只增加约 7%、时间增加约 25%；异步框架可将 locator/PRM 调用与
  rollout 并行。对在线 RL 预算紧张的团队有参考意义：不需要 stepwise Monte Carlo 估值。

  - 局部 rollout 长度不要过长：deep research 最多 5 轮、SWE 最多 20 轮，过长会引入下游噪声；可监控关键错误位置随训练后移（48.9%→69.3%），说明早期决策在改善。'
score: 9
source: arxiv-cs.LG
depth: full_pdf
---

## 动机

LLM Agent 在 deep research、软件工程等长程任务中轨迹可达数百轮，但 GRPO 只按二元结果奖励，约 30% 的训练组 reward 方差为零，且同一 trajectory advantage 被广播给所有 token。从 policy gradient 分解看，trajectory-level advantage 可拆为 action-specific credit、history offset 和 rollout noise 三项；后两项导致错误信用分配。实证分析显示：失败轨迹的状态值随步数下降；早期 prefix 的 outcome 方差更大；价值下降集中在少数动作。

## 方法关键点

FocalRL 由三部分组成：
- **Locator**：LLM 定位失败轨迹中的关键错误，输入失败轨迹、任务、ground-truth answer 和成功参考轨迹，输出 pivot index k 与修复 rubric ρ_k（包含 avoid error 和 redirect 两个标准）。
- **Bounded local rollout**：恢复到 pivot 前历史 H_k 作为共享前缀，采样 G 条至多 L 轮的局部 continuation；deep research 设置 L=5，SWE 设置 L=20。
- **Rubric-based reward**：局部 continuation 按“避免错误 / 重定向”是否满足给 0、0.5、1 分；full rollout 仍用最终结果奖励，两类 rollout 分别做 group normalization 后一起更新策略。

## 关键结果

在 deep research 基准上，FocalRL-4B 在五个 benchmark 上均超过同规模 baselines；FocalRL-9B 在 BrowseComp 上达到 57.9%，同设定 GRPO 基线为 43.5%，并超过多个 30B 搜索 Agent。在 SWE-bench Verified 上，FocalRL-4B 从 base 33.0 提升到 44.0，优于 GRPO 的 39.0。与 Tree-GRPO、ARPO、FocalRL-Full 相比，FocalRL 最后十步平均 accuracy 42.9%，分别高 7.6、10.6、6.6 个百分点。

消融中，随机 pivot + rubric 只比 GRPO 提升约 1.02 pp，而 locator 选择 pivot 额外带来 7.40 pp；rubric 将 process reward 与最终 outcome 的 AUC 从 0.60 提升到 0.71。训练总成本仅增加约 7%，时间增加 25%。

> 最值得记住的一句话：长程 Agent RL 不应把整条轨迹的 outcome 平均分配给所有动作，而应在关键决策点用局部 rubric 修复提供密集监督。

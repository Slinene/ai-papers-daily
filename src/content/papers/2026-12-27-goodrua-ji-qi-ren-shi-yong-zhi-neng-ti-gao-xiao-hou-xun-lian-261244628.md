---
title: 'GoodRUA: A Practical Recipe for Efficient Post-Training of Robot-Use Agents'
title_zh: GoodRUA：机器人使用智能体高效后训练的实用方案
authors:
- Jianlei Chang
- Weiyu Guo
- Xiangyu Xu
affiliations:
- Xi’an Jiaotong University
- AI2 Robotics
- The Chinese University of Hong Kong
arxiv_id: '2612.44628'
url: https://arxiv.org/abs/2612.44628
pdf_url: https://arxiv.org/pdf/2612.44628
published: '2026-12-27'
collected: '2026-12-31'
category: Agent
direction: Agent 在线强化学习后训练优化
tags:
- Robot-Use Agents
- GRPO
- Online RL
- Distillation
- Vision-Language Model
- Efficiency
one_liner: 提出动态配额采样、纠正性在线蒸馏与组一致性视觉增强，显著提升机器人智能体在线RL训练效率与成功率
practical_value: '- 动态配额采样思想可迁移至在线强化学习系统：监控 rollout 组的成功/失败分布，优先采样能产生部分成功部分失败（即高信息量）的样本，避开全成功或全失败的无效区域，大幅提升梯度利用效率。

  - 冷启动阶段使用纠正性蒸馏：教师模型对失败轨迹的中间状态给出纠正，生成部分修正的轨迹作为监督信号，可加速复杂任务或长 horizon Agent 的策略收敛，适用于对话策略或任务规划类
  Agent 训练。

  - 组一致性视觉增强：对同一训练组的多模态输入应用相同增强参数，在保证一致性的同时提升泛化，可借鉴到多模态商品理解或视觉引导的 Agent 训练中。

  - 工程上，动态分配 rollout 预算可显著减少无效采样和推理成本，适合大规模在线训练系统，特别是在资源受限的真实业务场景。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：在线强化学习（RL）训练机器人使用智能体（RUA）存在效率低与泛化差的问题。在二元终端奖励下，GRPO 遇到两类无效 rollout 组：全成功组浪费算力，全失败组无学习信号，导致困难任务探索停滞。

**方法关键点**：提出三项策略——① 动态配额采样：根据 layout 近期成功率分配 rollout 预算，优先采样可能产生部分成功/部分失败的组，提升信息密度；② 纠正性在线蒸馏：在困难任务冷启动阶段，让教师模型对失败轨迹的中间状态提供纠正，生成正样本引导自主探索；③ 组一致性视觉增强：对同一 rollout 组的视觉输入应用一致变换，增强泛化性。

**关键结果**：在相同模型初始化与 RL 更新步数下，informative rollout 组比例从 17.9% 提升至 51.0%；rollout 收集加速 3.37 倍，整体在线训练加速 2.42 倍；在 LIBERO、LIBERO-PRO、LIBERO-Plus 上成功率分别达 98.50%、88.12%、86.79%，较 Fast-RUA 提高 6.50、3.75、2.86 个百分点；达到 92% 成功率所需训练速度提升 5.0 倍。

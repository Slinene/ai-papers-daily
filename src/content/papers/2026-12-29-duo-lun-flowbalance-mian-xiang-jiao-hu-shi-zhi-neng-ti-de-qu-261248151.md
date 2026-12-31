---
title: 'Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive
  Agents'
title_zh: 多轮FlowBalance：面向交互式智能体的结果驱动自改进
authors:
- Kishan Panaganti
- Zixun Huang
- Haitao Mi
- Leowei Liang
affiliations:
- Tencent Hunyuan
- University of Pennsylvania
arxiv_id: '2612.48151'
url: https://arxiv.org/abs/2612.48151
pdf_url: https://arxiv.org/pdf/2612.48151
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: 多轮交互Agent · 结果驱动自改进
tags:
- Multi-turn agents
- FlowRL
- FlowBalance
- GRPO
- Outcome-grounded RL
- ALFWorld
one_liner: 提出多轮FlowRL/FlowBalance，仅用最终结果对完整交互episode做flow式策略自改进
practical_value: '- 多轮任务型Agent（导购、售后、App操作）可直接用最终结果（任务成功/订单完成）做RL自改进，无需逐轮人工标注：借鉴FlowRL/FlowBalance，只对策略动作token计分，环境观测仅作上下文，显著降低reward工程成本。

  - 长轨迹切分训练时，必须保留task/episode标识，跨segment聚合动作score后计算共享episode energy和task-group offset，再广播到每个训练行；行损失按动作token占比加权。这能防止microbatch内重新标准化改变episode比较，适合长对话、多步API调用策略训练。

  - 动作token长度归一化（α=1平均log-ratio）优于直接求和：ALFWorld上成功率提升3.4–4.4个百分点，并减少状态重复访问约5个百分点；对电商agent可减少无效搜索/API调用，降低交互轮数和成本。

  - 训练时额外guidance（参考策略或hindsight信息）仅在训练阶段使用，并按terminal advantage符号调制；评估时不需要额外信息。业务上可把后验成功/规则评分作为guidance，但需先验证其与最终指标对齐，否则可能不如纯outcome。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
多轮推理Agent需在信息收集、动作执行和观察利用之间协调，单步动作合法不代表任务完成。现有GRPO等outcome-based方法用最终结果改进策略，但把完整episode拆成多个训练段时会丢失episode级比较，且环境观测与策略动作需要区分。如何从Agent自身交互经验中学习完整策略，同时保留episode级结果反馈，是核心问题。

## 方法关键点
- **动作评分**：只对policy动作token计算log-ratio ℓ_i(θ)=Σ_k M_ik log(πθ/πref)，环境观测仅作为条件上下文，不计入loss或长度归一化分母。
- **episode target**：在task group内对terminal utility R(ξ_i)标准化得到advantage A_i；FlowRL用E_i=ηA_i，FlowBalance加入guidance G_i，即E_i=ηA_i+βG_i sgn(A_i)。
- **跨段保留**：长轨迹拆成多个训练行时，保留task/episode标识；聚合每episode的masked分数与动作token数，计算共享的episode energy和task-group offset b_x，再广播到该episode的所有行。
- **行加权拟合**：行损失按w_ir=L_ir/L_i加权，L_ir为该行动作token数；α=1时在参考初始化处保持完整episode梯度不变。
- **理论**：在固定环境动态的有限交互树上，证明理想outcome-only target能严格提升期望terminal score；guidance造成的性能下降上界与guidance和outcome continuation的残余错位二次相关；行分解损失可拆为完整episode损失、行内方差项和offset偏差项。

## 关键实验
在ALFWorld和AppWorld共8个model-environment设置上比较GRPO、OPSD、RLSD、SDPO。FlowRL在8个设置中全部超过GRPO，最高提升ALFWorld/Qwen3.5-9B +4.69个百分点，AppWorld/Qwen3.5-4B +5.91个百分点；FlowBalance在7个设置中超过GRPO。AppWorld/Qwen3.5-4B上OPSD崩溃到0%，FlowBalance达57.79%；Qwen3.5-9B上FlowBalance达67.86%，OPSD仅17.41%。动作token平均归一化提升ALFWorld成功率3.4–4.4个百分点，减少状态重复访问约5个百分点；AppWorld/Qwen3.5-9B上FlowBalance将触达轮数上限的episode减少31.1%，每成功rollout交互轮数降低11.9%。

## 最值得记住的一句话
多轮Agent自改进的关键不是给每步动作打分，而是把完整episode作为比较单元：只对policy动作token评分，跨训练段保留episode级target和共享offset。

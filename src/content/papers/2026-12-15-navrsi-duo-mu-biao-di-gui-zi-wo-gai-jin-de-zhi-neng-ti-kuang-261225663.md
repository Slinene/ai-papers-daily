---
title: 'NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses'
title_zh: NavRSI：多目标递归自我改进的智能体框架导航
authors:
- Chengzhi Liu
- Zhuo Liu
- Yichen Guo
- Yanqing Liu
- Yuxiang Lai
- Zhen Zhang
- Xin Yu
- Yuzhe Yang
- Xin Eric Wang
affiliations:
- University of California, Santa Barbara
- University of California, Santa Cruz
- Emory University
- University of Pennsylvania
arxiv_id: '2612.25663'
url: https://arxiv.org/abs/2612.25663
pdf_url: https://arxiv.org/pdf/2612.25663
published: '2026-12-15'
collected: '2026-12-17'
category: Agent
direction: Agent 多目标递归自我改进
tags:
- Agent
- RSI
- Multi-objective
- Pareto frontier
- Harness optimization
- LLM
one_liner: 提出 NavRSI，用演化 Pareto 前沿和技能库指导多目标 Agent harness 递归自我改进，兼顾效用、安全、成本
practical_value: '- 多目标评估：在电商 Agent（如导购、客服、广告文案生成）的 prompt/harness 自动优化中，不要用固定权重把多个目标压成一个标量，容易掩盖
  token 成本或安全等弱势指标；改用 Pareto 前沿跟踪每次迭代的 trade-off，每轮显式选择需要提升的弱目标。

  - 经验库复用：把历史 harness 修改的“成功/失败”按目标维度记录（类似 NavSkill），在新商品类目或新任务上快速复用，降低搜索 token 消耗；可以结合
  RAG 形式做小样本提示。

  - 在线探索策略：在流量有限的广告投放 Agent 中，采用每轮从当前 Pareto 解集中选父代、针对欠覆盖区域生成候选，可以比随机搜索更快找到多样化的高质量策略，适合多约束（ROI、转化、消耗）。

  - 工程实现：NavRSI 只修改 harness（prompt/hook）不更新模型权重，对业务友好，可在已有 LLM API 上直接迭代；其鲁棒性说明可替换底层
  proposer 模型。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：Agent 的递归自我改进（RSI）需要同时平衡多个冲突目标，如任务效用、安全、token 消耗、工具调用成本。现有方法要么用固定权重把多目标合并成单分数，容易掩盖弱目标；要么只用 Pareto 前沿做事后选择，缺乏搜索过程中的引导。

**方法关键点**：
- 提出 NavRSI，闭环多目标 Agent RSI 框架，利用不断演化的 Pareto 前沿动态引导搜索，优先改进表现不佳的目标，同时探索未被覆盖的权衡区域。
- 引入 NavSkill，轻量级、持续演化的技能库，从历史试验的成功/失败中按目标维度蒸馏经验，指导针对性的 hook 修改，并保留已有收益。

**关键结果**：在 4 个 Agent 基准、5 个 backbone 模型、匹配优化 token 预算下，NavRSI 在最佳 harness 综合得分和 Pareto 超体积上均优于代表性基线；同时展现强跨基准泛化能力，以及对不同 proposer 模型和初始 harness 的鲁棒性。

---
title: 'Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness'
title_zh: 异步强化学习：先平衡节点比例再约束数据陈旧度
authors:
- Kazuki Fujii
- Hayate Iso
- Yueying Li
- Pavani Majety
- Pantea Zardoshti
- Zichao Yue
- Shreya Gupta
- Rahul Raman
- Akash Mehra
- Parth Mannan
arxiv_id: '2612.39594'
url: https://arxiv.org/abs/2612.39594
pdf_url: https://arxiv.org/pdf/2612.39594
published: '2026-12-23'
collected: '2026-12-24'
category: Training
direction: 异步强化学习训练系统
tags:
- Asynchronous RL
- LLM Post-training
- Disaggregated Training
- Staleness
- Reinforcement Learning
- GPU Utilization
one_liner: 形式化节点配比与陈旧度的稳态排队关系，平衡后吞吐提升1.80-2.15倍
practical_value: '- 自研 LLM-based 推荐/Agent 模型做 RL 训练时，先按 train:rollout GPU 节点比匹配消费与生成速率，避免
  train-bound 下的高陈旧度；过度收紧 Wmax 会丢弃已完成 rollout，造成算力浪费。

  - 训练基础设施可借鉴其稳态排队关系，快速估算不同节点配比下的 step time 与 staleness，作为资源调度依据，而非盲目增加 rollout 节点。

  - 在训练看板中监控 train/rollout log-prob 不匹配（按早期步均值归一化），可作为训练崩溃的早期预警，早于 reward 下降，尤其适用于多轮
  Agentic RL。

  - 若 token-level loss 在高陈旧度下不稳定，可优先尝试 sample-level loss，其对 staleness 容忍度更高，降低调参压力。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：异步强化学习将训练与 rollout 部署到独立 GPU 节点以减少 LLM post-training 的 GPU 空闲，但陈旧数据对稳定性的影响常被简单用最大权重陈旧度 Wmax 上界约束，忽略了 train:rollout 节点配比才是决定实际陈旧度的核心。

**方法关键点**：形式化节点比例如何使执行在 train-bound（训练消费慢于 rollout 生成）与 rollout-bound（生成慢于消费）之间切换，通过稳态排队关系推导步时间与陈旧度；在 59 个推理 RL 运行（Qwen3-4B、Qwen3-30B-A3B）和多轮 agentic RL 上验证。提出先平衡节点配比，再设置 Wmax 作为陈旧度上界。

**关键结果**：在 train-bound 分配上平衡节点比例后，稳态更新吞吐提升 1.80-2.15×，300 步 wall-clock 时间降低 1.70-2.11×，达到目标 AIME 精度的时间加速 1.47-2.24×，且最终精度相当或更高，陈旧度保持在 2-3。所有 8 次训练崩溃均发生在 staleness>15 的 train-bound 分配下；sample-level loss 比 token-level loss 在更高陈旧度下更稳定；归一化的 train-rollout log-prob 不匹配在所有崩溃前提前预警，早于训练 reward 下降。多轮 agentic RL 表现出相同瓶颈与排队行为。

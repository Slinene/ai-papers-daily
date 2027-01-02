---
title: 'Robust-RSI: Fault Repair in Autonomous Model Training for Recursive Self-Improvement'
title_zh: Robust-RSI：递归自改进自主训练中的故障修复基准
authors:
- Zeyi Chen
- Enqi Cai
- Weifan Yu
- Zihan Ding
- Lejun Zhang
- Xianyang Liu
- Zihan Guo
- Fan Yang
- Qian Feng
- Guanchu Wang
affiliations:
- Shanghai Jiao Tong University
- Sun Yat-sen University
- Tongji University
- Shanghai AI Lab
- UC Berkeley
arxiv_id: '2612.50976'
url: https://arxiv.org/abs/2612.50976
pdf_url: https://arxiv.org/pdf/2612.50976
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: 自主训练 Agent 的故障修复评估
tags:
- Recursive Self-Improvement
- Autonomous Training
- Agent Benchmark
- Fault Repair
- Post-training
- LLM Agents
one_liner: 发布 Robust-RSI 基准，量化自主训练 agent 在提升模型分数时对训练管线故障的修复与引入，发现自改进不保证自校正
practical_value: '- 在推荐/搜索系统的自动化调参与模型迭代中，不要只以 held-out 指标为唯一目标，应独立追踪配置与代码层面的修复/回归，防止“分数更高但
  pipeline 更脆弱”的模型被选中。

  - 借鉴其故障注入与追踪方法，为实际训练/推理流水线建立故障注入测试，覆盖数据预处理、特征拼接、训练配置等环节，确保 agent 修改不会悄悄引入 bug。

  - 使用 LLM Agent 做自动实验或超参搜索时，设置 trial checkpoint 与 repair 日志，防止已修复问题在后续搜索中被覆盖丢失——论文发现超一半未修复故障早期曾修好但后来丢失。

  - 评估递归自改进系统时，同时监控“模型得分”和“环境健康度”，将其纳入 agent reward 或模型选择条件，避免 agent 丢弃有效修复。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**  
自主模型训练可能驱动递归自改进，但 agent 继承的训练管线若含未察觉的故障，会随迭代累积。优化模型分数是否同时修复管线故障，尚不清楚。

**方法关键点**  
Robust-RSI 提供 116 个可执行训练环境，覆盖四类 post-training 范式。将含故障的管线交给 agent，既评估模型 held-out 分数，也独立追踪哪些故障被修复、哪些新故障被引入。测试三个 agent 系统，在 0 到 10 次 trial budget 下观察。

**关键结果**  
在注入 10 个故障的管线上，trial budget 从 0 增至 10，平均 held-out 分数提升 14.9 分，但修复率从 89.5% 下降到 75.3%。超过一半在提交时仍未修复的故障，其实在早期 trial 已修好，却在后续搜索中丢失。即使 agent 选到更高分模型，也可能丢弃有效修复、保留新引入的故障。评估稳健 RSI 不能只看模型分数，还要看其是否真正修正所传递的训练管线。

---
title: Structural-Content Decoupled Graph Neural Network for Efficient Web Agent World
  Modeling
title_zh: 结构与内容解耦的图神经网络用于高效 Web Agent 世界建模
authors:
- Jiayuan Zhang
- Zhangcheng Wang
- Kaiquan Chen
- Juncheng Hu
- Zhenji Li
- Guotao Liang
- Rijie Zeng
- Jing Zhang
affiliations:
- Beihang University
- ByteDance Inc.
- Shanghai Jiao Tong University
arxiv_id: '2612.46670'
url: https://arxiv.org/abs/2612.46670
pdf_url: https://arxiv.org/pdf/2612.46670
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Web Agent 世界模型 · 结构/内容解耦
tags:
- Web Agent
- World Model
- GNN
- DOM
- Non-autoregressive
- Latency
one_liner: 用轻量 GNN 解耦 DOM 结构变化定位与内容预测，实现 16ms 级网页状态预测，比 LLM 生成式快约 180 倍
practical_value: '- 将动作评估拆成两阶段：先用轻量分类/定位模型筛选出可能影响的关键结构变化，再对少量候选做生成式细化，避免对每个候选 action
  都跑 LLM 自回归生成，适合需要批量 lookahead 的 Agent 决策场景。

  - 用 GNN 编码 DOM/界面结构而非直接让 LLM 生成页面变化：在业务中需要高频模拟用户操作后状态变化时，可以用 node-level 的 kept/modified/deleted
  预测替代逐 token 生成，牺牲少量 F1 换取约 180 倍延迟下降。

  - 非自回归内容预测头：对需要更新属性的节点并行输出，而不是按顺序生成 token，可显著降低线上响应时间，适合对多个动作做实时打分排序。

  - 在搜索推荐等领域，可以借鉴“结构化世界模型”思想：用轻量图网络快速估计交互后关键元素的状态变化，辅助粗排或策略筛选；但当前方法主要针对 Web DOM，业务迁移需要自定义图结构和属性空间。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

## 动机
Web agent 依赖世界模型预测动作后网页状态，以支持多候选动作前瞻搜索。现有 LLM 世界模型采用自回归生成网页变化，每个动作延迟高，无法高效比较多个候选 action。

## 方法关键点
将网页世界建模重新定义为节点级 DOM 突变预测，用单个轻量 action-conditioned GNN 完成。模型解耦为两个并行 head：
- 结构 head：对每个已存在节点分类为 kept / modified / deleted，只定位哪些元素会变化；
- 内容 head：非自回归地预测 modified 节点的更新属性，描述变成什么。

无需 LLM 微调，直接以 DOM 结构为图输入，利用 GNN 编码节点关系。

## 关键结果
在 RLVR-World 上，结构 F1 达到 0.843，接近强化学习微调生成式专家模型的 0.847。相同输入下，GNN 定位变化的中位延迟仅 16.1 ms，而专家模型生成编辑需 2.92 s，差距约 180 倍。在相同 GNN 主干的对照实验中，将变化定位与属性预测分离后，mean full F1 从 0.591 提升到 0.612，验证了结构与内容解耦的有效性。该设计使 Web agent 能在实际交互中快速比较多个候选动作，同时保持可接受的预测准确度。

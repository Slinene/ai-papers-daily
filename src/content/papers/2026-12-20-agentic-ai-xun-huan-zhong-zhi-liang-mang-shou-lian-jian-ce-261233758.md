---
title: Quality-Blind Detection of Settling in Agentic AI Loops
title_zh: Agentic AI 循环中质量盲收敛检测
authors:
- Shiqiang Wang
- Herbert Woisetschläger
affiliations:
- University of Exeter, United Kingdom
- IBM Research, Switzerland
arxiv_id: '2612.33758'
url: https://arxiv.org/abs/2612.33758
pdf_url: https://arxiv.org/pdf/2612.33758
published: '2026-12-20'
collected: '2026-12-22'
category: Agent
direction: Agent 循环停止策略
tags:
- Agentic Loops
- Stopping Criterion
- Quality-Blind Detection
- Coherence Metric
- LoopStop
one_liner: 为质量不可观测的 agentic loop 设计质量盲收敛检测器，以更少轮次取得更高质量
practical_value: '- 在搜索推荐系统的 Agent 工作流（query 改写、创意生成、排序策略迭代）中引入质量盲停止器，可依据 evaluator
  的 accept/reject 和 artifact 编辑 sketch 判断收敛，减少 LLM 调用与推理成本，避免过优化。

  - 不依赖真实 quality label 的特性适合线上无法即时获得 reward 的生成式推荐场景，例如生成式 item 描述或广告文案的多轮迭代，可实时截断低效
  loop。

  - 将 rejected round 作为 magnitude zero 累计到同一 coherence 分数中的设计，可迁移到带过滤器的生成 pipeline，统一处理接受与被拒绝的更新，增强停止判定的鲁棒性。

  - 结论提示固定预算轮次可能浪费计算甚至导致质量回退，业务中可优先用 coherence 类指标替代固定步数早停，尤其在高成本 A/B 测试或大模型推理资源紧张时。'
score: 7
source: arxiv-stat.ML
depth: abstract
---

动机：Agentic loop 中 generator 提案、evaluator 接受或拒绝，但 loop 通常无法观测真实质量，实际常用固定预算轮次，导致已收敛后继续运行浪费 compute，甚至质量回退。

方法关键点：
- 证明质量盲检测器无法判断质量单调增减，最多能估计剩余可能变化量。
- 将 artifact 哈希为 sketch，每次 round 的 edit 作为 sketch update。
- 在 sketch 路径上定义 coherence 指标：最近更新幅度中携带净 edit distance 的占比。
- 收敛后 successive edits 不再朝同一方向改变 artifact；用闭式函数近似收敛点 coherence 值。
- 算法 LoopStop 将每个 change 的 coherence 相对收敛值评分，并跨 artifact 发生变化的 rounds 累加；rejected round 作为 magnitude zero 进入同一累加，覆盖 evaluator 停止接受的情况。

结果：在多种 loop 家族上平均来看，LoopStop 在更少轮次取得更高质量，优于 adaptive baselines 和固定预算运行。

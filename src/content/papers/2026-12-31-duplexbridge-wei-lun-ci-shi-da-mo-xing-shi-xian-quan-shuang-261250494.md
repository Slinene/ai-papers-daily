---
title: 'DuplexBridge: Enabling Full-Duplex GUI Interaction with Turn-Based Large Multimodal
  Models'
title_zh: DuplexBridge：为轮次式大模型实现全双工 GUI 交互
authors:
- Caoyuan Ma
- Zhimin Zhang
- Ji Zhao
- Taiqiang Wu
- Wenzheng Chang
- Haiyuan Wan
- Shuai Dong
- Xuehui Wang
- Yongfu Zhu
- Wenqi Shao
affiliations:
- UTokyo
- JD.COM
- PKU
- SII
- HKU
arxiv_id: '2612.50494'
url: https://arxiv.org/abs/2612.50494
pdf_url: https://arxiv.org/pdf/2612.50494
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: Agent 全双工交互层
tags:
- Full-Duplex
- LLM Agent
- GUI Interaction
- Fine-tuning
- Interaction Layer
one_liner: 在客户端与轮次式规划 API 间加入小型全双工模型，解耦观察与规划，大幅降低调用成本并支持中途修正
practical_value: '- 可在已有 turn-based LLM API 上叠加小型全双工 controller，避免更换 planner，同时显著减少对昂贵大模型
  API 的调用次数和延迟；电商导购/客服 Agent 可复用此分层架构。

  - 训练 controller 的监督信号可来自可见结果、工具反馈和对比指令历史，从实际执行日志自动挖掘正负例，降低人工标注成本，适合迁移到对话式推荐或 workflow
  agent 的交互策略优化。

  - 将连续观察与按需规划解耦，用本地小模型判断任务进度和用户修正意图，替代高频异步轮询，可将 matched-success planner calls 降低
  91.5%，对成本敏感的广告投放/商品运营 Agent 有直接价值。

  - 若业务中需要用第三方 planner（如 DeepSeek、MiniMax 等）但需要实时交互，可参考 duplex controller 支持用户中途取消/修改任务，避免错误交付。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

动机：开源 GUI 助手要避免昂贵的 OpenAI Skydive，会用更便宜的第三方 turn-based planner，但此类 API 在生成回复时不能接收新输入，无法实现类 Skydive 的全双工交互；若用高频异步轮询则 planner 调用成本高、延迟大。

方法关键点：DuplexBridge 在客户端与规划 API 之间插入一个小型微调的原生全双工模型作为交互控制器。它把持续观察和按需规划解耦：控制器观看任务进展，而不反复询问 planner 是否等待；在 planner 工作中仍能接受用户修正。监督信号来自可见结果、工具反馈和对比指令历史。

关键结果：离线 Workday-50 上，交叉编辑撤销 49/50（98.0%）、四路授权与重新调度 23/25（92.0%）、零无效输出。在线 AnyDive 92 个任务中，完成率 95.7%（88/92）、零错误交付；matched-success planner calls 从 2,612 降到 223（较高频异步轮询降低 91.5%），从 752 降到 223（较 AnyDive 降低 70.3%）；中位发布到交付延迟 1.87 s，优于异步 1.99 s 和 AnyDive 5.24 s；host-fallback 仅 4.6%。

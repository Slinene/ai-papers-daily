---
title: 'AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle'
title_zh: AS1Bench：面向智能体全生命周期的 System-One 决策评测基准
authors:
- Zifei Shan
- Yao Zhou
- Haolin Yan
- Dahai Peng
- Lifan Zhao
- Jizhan Fang
- Qian Chen
affiliations:
- WeChat, Tencent
arxiv_id: '2612.22634'
url: https://arxiv.org/abs/2612.22634
pdf_url: https://arxiv.org/pdf/2612.22634
published: '2026-12-13'
collected: '2026-12-17'
category: Eval
direction: Agent 决策模型评测基准
tags:
- Agent Lifecycle
- System-One
- Benchmark
- Decision Model
- Evaluation
- LLM-as-Judge
one_liner: 发布覆盖智能体生命周期 80 个决策任务的基准，发现专用决策模型比同规模直接输出 judge 高 6.0-8.3 个百分点
practical_value: '- 在电商客服/导购 Agent 中，把记忆相关性、技能选择、响应验证、安全判断等局部决策拆出来，用专用小模型（System-One
  decision model）而非让大模型直接输出，可降低时延和成本；论文在 2B–27B 同规模下领先 6.0–8.3 个百分点，适合线上高频判断。

  - 构建内部决策模型评测集时，不要只改编公开数据，要加入 agent 真实轨迹和开放环境 rollout；AS1Bench 显示 agent-native item
  普遍更难，且长轨迹完成验证是主要短板，电商多轮会话需要专门补这类样本。

  - 优先优化多步失败定位与执行反思触发两个环节：论文指出这两类仍是瓶颈，对应电商 Agent 售前导购/售后流程，可围绕是否定位到失败步骤、是否触发反思策略做专项训练和评测。

  - 数据质量控制可参考“双前沿模型一致 + 有参考标签三方一致”，低成本生成高质量决策标注，适合搜索推荐 Agent 的快速迭代。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：智能体执行中大量局部决策（技能选择、记忆相关性、评分、验证、安全）缺乏覆盖全生命周期的评测；System-One 决策模型兴起，但缺 agent-native benchmark。

**方法关键点**：AS1Bench 按 agent 生命周期组织，包含 15,696 条文本、8 个领域、80 个任务，任务类型为分类选择、二值判断或有序打分；来源包括既有基准改编、程序规则生成、agent trajectory 与开放环境 rollout；质量控制采用双前沿模型一致 + 有参考标签时三方一致。评估 18 个开源/闭源决策模型。

**关键结果数字**：总体 accuracy 44.3%–76.2%，头部空间大；18 个模型中有 17 个在 agent-native item 上低于 adapted item，差距集中在长轨迹完成验证；多步失败定位与执行反思触发仍为瓶颈；在 2B–27B 四个匹配参数规模，最强专用决策模型超过同规模直接输出 Qwen3.5 judge 6.0–8.3 个百分点。

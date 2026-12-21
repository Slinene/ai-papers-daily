---
title: 'Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents'
title_zh: 递归任务演化：学习者引导的终端 Agent 任务构建
authors:
- Derek Li
- Shaopeng Guo
- Chen Zhong
- Zhenhang Weng
- Siyu Qi
- Qianyi Sun
- Kaiyang Guo
- Longfei Li
- Yingxue Zhang
- Feng Wen
affiliations:
- Huawei Noah's Ark Lab
- Department of Foundation Model, 2012 Labs
arxiv_id: '2612.10994'
url: https://arxiv.org/abs/2612.10994
pdf_url: https://arxiv.org/pdf/2612.10994
published: '2026-12-07'
collected: '2026-12-21'
category: Training
direction: 终端 Agent 训练 · 学习者引导任务演化
tags:
- terminal agents
- task synthesis
- learner-guided curriculum
- multi-agent construction
- SFT
- state grafting
one_liner: 基于学习器自身尝试的失败模式做技能嫁接与状态嫁接，Qwen3.5-27B 在 Terminal-Bench 2.1 pass@1 从 42.7%
  提升到 62.6%
practical_value: '- 把真实用户或 Agent 的失败会话做成技能缺口库：在电商导购、广告投放或客服 Agent 中，对失败轨迹做归因，抽取出反复出现的操作缺陷（参数校验、权限恢复、格式转换、API
  误用），再通过 skill grafting 把该技能嵌入新的仿真任务或训练示例；这比人工写 case 更贴合当前模型的真实弱点。

  - State grafting 适合多轮推荐/会话式 Agent：不要只从 session 终点学，而从用户中途流失或 Agent 误操作后的状态开始构造继续任务，训练模型学会修复与继续；工程上可以复用
  checkpoint/状态快照和 compact history，解决长轨迹后段决策缺乏监督信号的问题。

  - Verifier 与题目/环境构建解耦，verifier 只读公开指令与环境、不读参考解，能显著减少 reward hacking；在评估推荐 Agent
  的 SQL/API/工具调用时，可单独配置独立校验器生成测试，同时检查正确完成与违规边界。

  - 用 learner pass rate < 0.5 且 teacher 能过的条件筛选训练任务，做自适应课程；对 LLM reranker/planner
  或工具调用策略微调，可周期性用当前模型评估候选数据池，只挑「不会但可学」的样本补充进下一轮 SFT，比静态采样更高效。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**
终端 Agent 训练越来越依赖环境扩展与任务合成，但同一批任务对不同学习器效果不同，静态数据无法匹配当前模型能力。现有方法要么按固定技能合成，要么只看 solver，不利用学习者自身失败轨迹。RTE 把任务构建放进学习循环，用当前 learner 的失败与中间状态决定下一批练什么。

**方法关键点**
- 学习器信号：Reviewer 选择 learner pass rate < 0.5 且固定 solver 能过的任务作为父任务；从失败轨迹中识别反复缺失或误用的技能写入技能库；标记有价值的中间决策点。
- Skill grafting：把 learner 在某任务上缺失的技能变成另一任务的必须步骤，采用 6 种变异（参数变化、错误初始态、工作流加深、额外约束、接口重组、角色转换）；验证者独立检查目标技能是否被真正要求。
- State grafting：回放 learner 轨迹到被标记 step，恢复文件、依赖与运行时条件，并压缩可见历史，让 solver 从 learner 实际到达的状态继续；支持 continuation、recovery、goal-extended 三种子任务。
- 多 Agent 构建：Task Architect 写公开指令和授权环境变更；Environment Builder 在沙箱中实现；Verifier Author 只根据公开指令和生成环境写测试，看不到目标技能或参考解。子任务可继续做下一轮父任务。
- 训练循环：每代内两轮构建；每代结束用同一 SFT recipe 在全部已审轨迹上微调，下一代用新 learner 引导构建。

**关键结果**
- Terminal-Bench 2.1 全 89 任务：Qwen3.5-27B pass@1 从 42.70% 提升到 62.64%，pass@4 从 61.80% 提升到 76.40%；同基座 RST-27B 为 48.31%/59.55%。
- 使用 5.8k 条审阅轨迹、4,077 个任务；固定 200 任务采样下覆盖 147 个技能，TMax/RST/FACET 为 84/76/47；稀有技能覆盖 150 vs 25/26/14。
- 构建通过率 73.0%，高于 Nemotron-Terminal 复现的 54.9%；verifier 同时接受正确变体并拒绝违规变体 7/8，优于 TMax 5/8、RST 2/8。

**一句话记忆**
让模型自己的失误定义下一批训练任务，把任务构建从预处理变成 learner-in-the-loop 的递归课程。

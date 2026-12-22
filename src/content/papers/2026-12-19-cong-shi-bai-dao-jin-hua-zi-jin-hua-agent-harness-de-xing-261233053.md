---
title: 'From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses'
title_zh: 从失败到进化：自进化 Agent Harness 的行为规范
authors:
- Ruishan Fang
- Xin Ye
- Huaisheng Zhu
- Bowen Ding
- Jingang Wang
- Zhengyu Chen
- Tao Lin
affiliations:
- Zhejiang University
- Westlake University
- Meituan
- University of the Chinese Academy of Sciences
arxiv_id: '2612.33053'
url: https://arxiv.org/abs/2612.33053
pdf_url: https://arxiv.org/pdf/2612.33053
published: '2026-12-19'
collected: '2026-12-22'
category: Agent
direction: Agent Harness 自进化 · 行为规范解耦实现
tags:
- Agent Harness
- Self-Evolving Agents
- Behavioral Rubrics
- Hierarchical Memory
- SWE-bench
- Recursive Self-Improvement
one_liner: 提出行为规范作为中间层解耦行为目标与 harness 实现，提升 agent harness 自进化的泛化效果
practical_value: '- 在电商/搜索的 Agent 场景中，把失败轨迹先抽象成「行为规范」（如“重试必须伴随实质代码/参数变更”“修改共享状态前先验证当前值”），再让编辑器选择
  prompt 或工具层的实现，比直接按 trajectory 改 prompt 更可复用、跨任务泛化。

  - 用 hierarchical experience memory 保存「执行证据 → 行为规范 → 历史 harness 实现 + 评估结果」的链路，并用
  frozen text encoder 做 top-3 检索；这可以直接复用到推荐策略自进化、query 改写规则库、Agent 工具配置优化等场景，形成可累积的经验资产。

  - 每轮同时生成 structural（工具/middleware）和 guidance（prompt/memory）两个候选，若互补再合并第三个候选，统一在
  held-in set 上评估选优；这种「双通道编辑 + 兼容合并」的候选生成结构能提高 harness 修改的多样性和成功率。

  - 跨环境迁移只迁移「行为规范」而不是完整 harness 或 trajectory，且需要适用性筛选（human/LLM-selected 优于 import
  all）；在业务中可把历史场景沉淀的行为规范迁移到新业务/新 agent 场景，但必须做领域适配性筛选。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
LLM agent 的能力不仅取决于底层模型，还取决于管理 context、tools、execution strategies 的 harness。自动进化 harness 能在不更新模型参数的情况下提升 agent 能力，但现有方法大多直接根据执行轨迹反馈修改具体 harness 组件，缺乏「应该改变什么行为」和「如何实现该行为」之间的中间抽象，导致经验难以复用、修改难以跨任务泛化。

## 方法关键点
- **Behavioral Rubric 结构**：将失败轨迹诊断抽象为行为规范 \(\rho=(g_\rho,a_\rho,b_\rho,E_\rho)\)，分别描述期望行为、适用场景、边界约束和支持证据；行为规范与具体实现无关，可指导 prompt、memory、tools、middleware 等不同组件。
- **Rubric-guided Harness Evolution**：每轮从当前 harness 执行轨迹中生成行为规范，检索历史相似规范及其关联证据和实现，分别生成 structural（工具/middleware）和 guidance（prompt/memory）两个候选；若二者互补且兼容，再生成一个合并候选。所有候选在 held-in set 上评估，选最优进入下一轮。
- **Hierarchical Experience Memory**：维护 execution evidence → behavioral rubric → historical realizations + evaluation outcomes 的分层索引，使用 frozen text encoder 做相似度检索，top-3 作为编辑参考，实现跨轮经验复用。

## 关键实验
在 SWE-bench Verified 和 AppWorld 上，使用 GPT-5、GLM-5、MiniMax-M2.5 三个 backbone，对比 AHE、ReasoningBank、ACE，共享相同的 bash-only / execute_code 初始 harness。

- SWE-bench Verified 上，RHE overall success：GPT-5 68.67%（初始 61.40%），GLM-5 76.73%（初始 72.13%），MiniMax-M2.5 75.80%（初始 73.20%），均优于 AHE 等 baseline。
- AppWorld 上，GLM-5 从 75.00% 提升到 92.22%，GPT-5 从 89.44% 提升到 93.52%，MiniMax-M2.5 从 53.15% 提升到 63.52%。
- Ablation 显示，引入行为抽象比 trajectory-driven editing 高约 1.4 个点；记忆复用进一步加分并提前收敛，combined realization 优于仅 guidance 或仅 structural。
- 跨环境迁移：从 SWE-bench 选出 6 条 human-selected rubrics 迁移到 AppWorld，overall 提升到 64.44%（target-only RHE 为 63.64%）；import all 40 条反而下降，说明适用性筛选很关键。

## 最值得记住的一句话
把「该改什么行为」抽象成独立的 behavior rubric，与「具体怎么改 harness」解耦，是 harness 自进化实现跨轨迹、跨环境泛化的核心。

---
title: 'SkillRefiner: Offline Skill Refinement from Historical Agent Traces'
title_zh: SkillRefiner：从历史执行轨迹离线优化智能体技能
authors:
- Anirudh Khatry
- Calvin Smith
- Greg Durrett
- Isil Dillig
- Graham Neubig
affiliations:
- The University of Texas at Austin
- OpenHands
- New York University
- Carnegie Mellon University
arxiv_id: '2612.22969'
url: https://arxiv.org/abs/2612.22969
pdf_url: https://arxiv.org/pdf/2612.22969
published: '2026-09-29'
collected: '2026-12-17'
category: Agent
direction: Agent 技能离线优化
tags:
- Agent Skills
- Offline Refinement
- Trajectory Clustering
- Evidence Gating
- LLM Agents
- Skill Optimization
one_liner: 用历史轨迹结果聚类与证据门控做离线技能精炼，以极低 token 成本提升 Agent 表现
practical_value: '- 在电商/推荐 Agent 场景，已有大量真实交互日志就是现成的训练语料；不必反复在线评测，可以先按成功/失败分区，再用 embedding
  + UMAP/HDBSCAN 聚出高频行为模式，从聚类级别提炼 SOP，比逐条学习更稳、更省 token。

  - 对失败样本注入业务反馈（如转化差、客诉、人工审核不通过）后再总结，生成 guardrail 或约束；用 LLM 对候选规则做证据门控，只保留被证据支持的建议，避免“看似合理但无数据支撑”的规则污染线上策略。

  - 将“何时不推荐/不操作”也作为优化目标，尤其在高风险场景（大促、广告投放）学习降低误动作，类似 PR review 中学会不在无证据时乱提修改意见。

  - 工程实现可借鉴：用 Qwen3-Embedding 对轨迹摘要向量化，UMAP+HDBSCAN 自动聚类，无需复杂调参；离线批处理成本仅为 replay 优化方法的
  1/10～1/40，适合延迟反馈场景。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
LLM Agent 依赖 skill 描述流程、工具使用策略，skill 缺陷会引发跨用户、跨任务系统性错误。现有 skill 优化方法如 GEPA、SkillOPT、SkillGrad 依赖重放任务并即时评估，成本高且无法处理延迟反馈（如 PR review 需等 merge 后才知道质量）或环境不可重放。实际上部署中的 Agent 积累了大量历史执行轨迹和结果，天然包含监督信号。

## 方法关键点
SkillRefiner 完全离线利用历史轨迹，分五步：
1. **轨迹总结**：用 LLM 将长轨迹压缩为任务上下文、推理策略、关键工具调用与结果；失败轨迹额外附上 evaluator 反馈（如电子表格差异单元格、答案差异），形成证据增强表示。
2. **按结果分区聚类**：成功与失败分别用 Qwen3-Embedding-4B 嵌入，经 UMAP 降维 + HDBSCAN 聚类，识别反复出现的行为模式，单例簇视为噪声。
3. **簇级编辑生成**：每个簇产生一个候选技能编辑；成功簇强化有效行为，失败簇提出 guardrail 或过程修正，由 LLM 先验生成修复假设。
4. **证据门控**：对失败衍生提案再用独立 LLM 判断其是否被簇内证据支持，过滤无根据修改。
5. **技能合并**：将正负提案与初始 skill 合并，处理冲突并保留未被针对的原有指导。

## 关键实验与数字
在 SpreadsheetBench、DAPO-Math、生产 PR review 三个领域，使用 GPT-5.4-mini 与 MiniMax-M2.7 两个模型，8 个设置全部优于初始 skill，并在所有设置处于性能-成本前沿。
- SpreadsheetBench + LLM skill + GPT-5.4-mini：准确率 84.0（初始 77.5），超过 Trace2Skill 79.0、GEPA 78.5，仅用 1/2.5 的 Trace2Skill token、1/42 的 GEPA token。
- 弱模型 MiniMax-M2.7 上提升更明显，说明显式程序性指导对弱 Agent 更有效。
- PR review 中 GEPA 无法应用，SkillRefiner 仍把 F1 从 0.16 提到 0.18。
- 消融：摘要、失败集群、证据门控贡献最大；成功集群贡献较小。

## 最值得记住的一句话
把历史轨迹按结果聚类后做“簇级技能编辑 + 证据门控”，能以 1/10～1/40 的成本达到或超过 replay 优化。

---
title: 'WeLA: Everything as Evidence for Local Personal Agents'
title_zh: WeLA：本地个人 Agent 的“一切皆证据”机制与训练
authors:
- Zhiqiang Yuan
- Jinzhe Liu
- Liwei Yang
- Yang Liu
- Qiwei Yan
- Zhongyan Hou
- Yu Qiu
- Xudong Yan
- Peixiang Luo
- Jiapei Zhang
affiliations:
- WeChat AI, Tencent
- University of Chinese Academy of Sciences
arxiv_id: '2612.28175'
url: https://arxiv.org/abs/2612.28175
pdf_url: https://arxiv.org/pdf/2612.28175
published: '2026-12-17'
collected: '2026-12-18'
category: Agent
direction: Agent 证据管理与强化学习训练
tags:
- Agent
- Evidence Management
- GRPO
- On-Device
- Trajectory Reward
- Personal Assistant
one_liner: 提出分离完整证据账本与有界激活视图的本地 Agent 运行时，并用 outcome-gated 轨迹奖励训练证据引用与检索质量
practical_value: '- 在电商/推荐 Agent 中，把完整证据账本与当前激活视图分离，避免无限拼接 transcript；每次检索/计算后只把高价值
  evidence 放入当前上下文，超预算则回收但保留可寻址地址以便后续恢复，这对多跳商品对比、用户行为归因很实用。

  - 用共享 backbone 的非自回归 evidence-role classifier 给候选证据打 support/challenge/contextual/irrelevant
  标签，避免额外生成 tokens；在推荐解释或广告文案 Agent 里，可以对召回的 item 评论、行为记录先分类，只激活 support/challenge
  证据，降低延迟和上下文成本。

  - 轨迹奖励设计采用 outcome-gated：答案质量作为 credit 上限，citation 和 retrieval 质量决定保留比例（w_C=0.2,
  w_T=0.1），能防止只优化 citation 而牺牲答案；做 LLM 排序/生成式推荐的 RL 训练时，可借鉴这种“主目标封顶 + 证据质量折减”的奖励结构。

  - 构造合成用户行为 benchmark 时，用真实数据的聚合统计先验校准分布，不泄露 private content；电商/广告团队可以类似地生成合成行为序列来做离线评测和
  Agent 训练。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机

个人 Agent 需要从聊天、支付、照片、社交动态等跨月跨源记录中做可验证推理，但本地设备上 context、memory、算力都受限。直接扩大上下文会增加 KV cache 和延迟，模型在长上下文中也可能忽略关键证据；而摘要压缩会丢失 record-level provenance，遗漏反证或把推断固化成事实。现有 RAG、memory、context-management 方法缺少对可追溯证据恢复和跨源覆盖的联合支持。

## 方法关键点

- 将问题形式化为 **Verifiable Evidence Bottleneck**：分离完整可恢复的证据账本 L_t 与有界激活视图 V_t，要求当前视图足够支持推理，同时账本保留完整 provenance 供后续验证和恢复。
- **WeLA-H 运行时**：每步 action 后把观测注册进可寻址 ledger，条目含 id、类型、原始 payload、紧凑 fact、角色、置信度、provenance；共享 backbone 上的非自回归 evidence-role classifier 为候选分配 support/challenge/contextual/irrelevant 角色，不做 token 生成；激活时优先 support/challenge 证据，超预算回收但账本仍可搜索和重新激活。
- **WeLA-R 训练**：轨迹奖励 R = O(1 - Σ w_k(1-q_k))，答案质量 O 是 credit 上限，citation 质量 C 和 trajectory retrieval 质量 T 决定保留多少 credit；同时用冻结 teacher 标注的 classification loss 单独更新 role head，不回传梯度到 Actor。
- **WeTrace benchmark**：用匿名聚合先验校准，构造 238 个合成个人世界、657K life events、785K records、38K closed-evidence tasks，其中 66% 任务需要多源证据。

## 关键实验

- 在 matched context budget 下，WeLA-H 在 2K-token 取得 Macro Evidence F1 0.5929，高于 SCROLL 0.5484、ACON 0.4897；2K 下的 F1 也超过各 baseline 在 8K 下的成绩。
- 与 Search-R1、ReSearch、ZeroSearch、StepSearch 等搜索增强推理方法对比，WeLA 在 Qwen3-1.7B/4B 上六项指标平均相对提升 26.8%；Evidence F1 在 1.7B 上从最强 baseline 的 0.1623 提升到 0.3217（+98.2%），4B 上从 0.2574 提升到 0.4250（+65.1%）。
- 消融显示，完整奖励 O+C+T 相比只有 answer outcome O，答案质量三项略有下降，但 Evidence F1 从 0.2527 提升到 0.3217，source-level 指标也更高。

最值得记住的一句话：**上下文不是检索结果的堆积，而是可寻址、可回收、角色感知的证据状态。**

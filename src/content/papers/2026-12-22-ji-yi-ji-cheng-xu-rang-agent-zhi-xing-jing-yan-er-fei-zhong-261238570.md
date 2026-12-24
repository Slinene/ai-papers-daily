---
title: 'Memory as Program: Should Agents Run Their Experience Instead of Rereading
  It?'
title_zh: 记忆即程序：让 Agent 执行经验而非重读经验
authors:
- Tianyi Tang
- Yuyang Li
- Jie-Jing Shao
- Haiyan Yin
affiliations:
- CFAR, IAIC, A*STAR, Singapore
- National University of Singapore
arxiv_id: '2612.38570'
url: https://arxiv.org/abs/2612.38570
pdf_url: https://arxiv.org/pdf/2612.38570
published: '2026-12-22'
collected: '2026-12-24'
category: Agent
direction: Agent 记忆程序化控制
tags:
- Agent Memory
- Programmatic Control
- LLM Agents
- Web Navigation
- Symbolic Interface
one_liner: 提出 MemAP，将 Agent 经验编译为可执行程序，通过约束与回报价值直接决定动作选择，在 WebArena 上显著超越记忆基线
practical_value: '- 在电商搜索/导购 Agent 中，把历史交互（如某类目下价格过滤失败、某操作被拒）编译为符号化约束，决策时硬过滤候选动作，避免重复错误；例如“相同类目/价格区间下已失败的动作不可选”。

  - 用结构性检索替代纯 embedding：将 query 和记忆都解析为实体-关系图，用可转移性权重加权历史回报来估算动作价值，比把记忆当 context 更稳定，且随记忆库增长检索精度下降更慢（Hit@5
  损失仅为 dense RAG 的一半）。

  - 记忆状态与程序定义分离：只更新记录、转移权重、阈值，不改代码逻辑，便于线上迭代和灰度；反馈可追溯，能快速修复错误标签（论文中 89.5% 损坏标签 3 轮内修复）。

  - 探索机制：当回报支持不足时，优先选择 novelty 高的动作（被覆盖少），适合冷启动/新类目场景，可减少无效尝试。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
现有 LLM Agent 记忆通常作为上下文重读，记忆对动作选择的影响依赖模型解释，是 advisory 而非 control；检索系统修改存储内容但不指定决策如何改变。需要让记忆直接参数化决策规则，明确哪些动作可采纳、如何估值。

## 方法关键点
- **MemAP 框架**：将经验编译为可执行程序，由程序状态 Φ_t 配置，包括符号化记忆接口、检索程序、约束程序、价值程序、新颖性程序与控制策略。
- **符号化记忆**：记忆记录 m_i = ⟨s_i, q_i, a_i, r_i, ℓ_i⟩，解析为实体-关系图表示 u(m)，维护转移性图 G 衡量经验转移权重。
- **检索程序 F_R**：根据 σ_G(x, m_j) ≥ τ_sim 筛选可转移经验。
- **约束程序 F_C**：相同符号上下文下，若记录标记动作不可采纳则硬过滤，防止重复错误。
- **价值与新颖性程序**：F_V 用相似度加权回报估算动作价值；F_N 用负平均可转移性表示新颖性；价值超过 τ_R 则 exploit，否则 explore。
- **程序进化**：交互反馈通过 ReflectLLM 更新记忆记录、转移权重、阈值 τ_sim 和 τ_R，程序函数定义固定，支持可追溯修正。

## 关键结果
- WebArena 上 MemAP 以 GPT-4o 达到 61.9%，GPT-5 达 68.7%；对比 A-MEM 27.7%、ASI 29.4%、AWM 35.5%、NesyProAct 58.2%。
- 消融：完整 57.9%，去掉结构化检索 31.8%（-26.1pp），去掉评分 40.9%（-17.0pp），去掉约束 34.5%（-23.4pp），去掉进化 33.5%（-24.4pp），记忆作为上下文仅 22.7%（-35.2pp），无记忆 11.5%。
- 跨站点泛化：Amazon 25.6% vs A-MEM 15.4%，Target 19.4% vs 11.1%，成功轨迹步骤更少。
- 记忆增长：Hit@5 从 59 增至 2325 时，MemAP 仅下降 14pp，dense RAG 降 29pp，A-MEM 降 35pp，最大规模是 A-MEM 两倍。
- 重复错误率：MemAP 将重复错误率降至 0.3%，A-MEM 为 10.6%。

## 值得记住的一句话
记忆不应只是上下文，而应编译为可执行程序，通过可采纳性约束与回报价值直接决定动作选择，并随反馈进化。

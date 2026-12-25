---
title: 'Organizational AGI: From Autonomous Agents to Self-Evolving Organizations'
title_zh: 组织通用人工智能：从自主 Agent 到自演化组织
authors:
- Cheng Yang
- Youjin Wang
- Kun Liu
- Haiyuan Wan
- Xiang Liu
- Yufei Lu
- Taiheng Pan
- Jieheng Zhang
- Xingguo Xu
- Xiao Sun
affiliations:
- NoetixAI Research, AIX Community
- Tsinghua University
- Sudo AI
- Dalian University of Technology
- Shanghai Artificial Intelligence Laboratory
arxiv_id: '2612.31967'
url: https://arxiv.org/abs/2612.31967
pdf_url: https://arxiv.org/pdf/2612.31967
published: '2026-12-23'
collected: '2026-12-25'
category: MultiAgent
direction: 多智能体组织自演化与治理
tags:
- Multi-Agent
- Self-Evolving
- Organizational AI
- Agent Architecture
- Coordination
- Safety
one_liner: 将 AGI 目标从单体模型转向可持久、自演化的 Agent 组织，并提出成熟度框架与量化验证
practical_value: '- 在电商/广告 Agent 团队中把协作规则、投放策略、审核 SOP 写入共享 memory 或 runbook，跨 session
  持久化，避免每次重新编排时丢失上下文；可显著降低多 Agent 链路在长周期任务中的退化。

  - 将 coordination code 视为可版本化资产，从历史运行日志中更新协作流程；业务上可用类似 CI 的回归机制，线上异常时滚回 stable 版本，减少
  unchecked edits 带来的级联错误。

  - 采用 cost-benefit self-evolution 目标：每次组织/流程变更须通过通信成本与人工 review 成本阈值，防止频繁重构 prompt
  或 Agent 角色导致 ROI 下降；适合管控 RAG/多 Agent 推荐链路的结构漂移。

  - 关注 agent 替换的鲁棒性：把单个模型/工具封装成稳定角色接口，共享协作规则，使更换更强模型时整体团队指标不显著下降；在生成式推荐中替换创意/召回 Agent
  时尤其适用。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有 LLM Agent 系统多为固定角色的临时 chat pipeline，长周期任务中易出现上下文丢失、共享文件/数据库被随意修改导致级联错误、替换单个 Agent 丢失隐性协作习惯。论文将 AGI 目标从单体模型转向可持久、自演化的组织级智能。

**方法关键点**：
- 形式化 5 级组织工作等级，并提出双轴成熟度框架：组织自主性 vs 运营保障。
- 给出四模块参考架构：collective cognition、environment execution、organization coordination、safety governance。
- 定义 cost-benefit self-evolution 目标，要求结构变更必须覆盖通信与人工审核成本。

**关键结果**：对 210 个 Agent 架构与基准的量化分析显示，自适应通信结构、根据历史运行更新 coordination code、存储共享协作规则，能让 Agent 团队优于固定 pipeline，并在替换成员后保留性能；但复杂企业任务精度仍大幅下降，多年业务模拟表明构建可靠的长寿命 Agent 组织仍是开放挑战。

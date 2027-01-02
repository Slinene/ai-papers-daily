---
title: 'MetaEnv: Learning to Build an Agent-Native World'
title_zh: MetaEnv：学习构建 Agent 原生世界
authors:
- Zihao Li
- Sirui Chen
- Xuying Ning
- Tianxin Wei
- Xiyuan Yang
- Jingrui He
affiliations:
- University of Illinois Urbana-Champaign
arxiv_id: '2612.39189'
url: https://arxiv.org/abs/2612.39189
pdf_url: https://arxiv.org/pdf/2612.39189
published: '2026-12-22'
collected: '2027-01-02'
category: Agent
direction: Agent 环境优化与经验迁移
tags:
- Agentic World Optimization
- Environment Adaptation
- Experience Transfer
- LLM Agent
- Meta Learning
one_liner: 提出 Agentic World Optimization，通过经验迁移改造人类环境以适配 AI Agent，MetaEnv 框架取得 SOTA
practical_value: '- 在电商搜索/推荐场景，若要让 LLM Agent 操作商品页、搜索结果页或下单流程，不应让 agent 硬啃原始 HTML/DOM，而是参考
  MetaEnv 的 adapter 思路，为不同品类、站点或页面模块生成轻量环境适配层，将人类导向的界面转换为 agent 可高效解析和操作的结构化接口。

  - 构建“环境经验库”：将日常在各类页面、API、终端上的适配经验（如分页处理、反爬应对、动态渲染等待、动作空间简化）结构化存储，用相似性检索快速为新环境生成
  adapter，减少重复调试，类似 RAG 在环境适配上的应用。

  - 蒸馏通用设计原则：区分人类用户与 agent 在信息获取和动作执行上的差异（视觉布局 vs 文本线索、鼠标点击 vs API 调用、长页面滚动 vs 分块获取），形成内部规范，指导推荐落地页、商品详情页、搜索结果页同时兼容人类与
  agent 访问，提升 agent 操作成功率。

  - 在 Agent 与推荐系统结合的架构中，把环境适配作为独立模块（而非 agent 能力的一部分），可让 agent 专注于决策与推理，降低上下文消耗和误操作，与业务弱耦合，便于跨场景复用。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：当前 AI agent 研究多聚焦于让 agent 适应人类世界，但人类导向的数字环境未必适合 agent 的能力与约束。受生态位构造理论启发，论文提出 Agentic World Optimization，主张改造环境本身以更好地支持 AI agent。

**方法关键点**：MetaEnv 是一个经验引导框架，利用共享人类中心约定促进跨环境经验迁移。它从两个互补层面汲取适应经验：一是蒸馏反映 agent 与人类在能力、约束上差异的一般原则；二是基于目标环境相似性检索环境特定经验，并结合局部探索构建环境专用 adapter。理论上分析了经验迁移的增益和 adapter 的表达能力。

**关键结果**：在多个覆盖不同真实场景的基准上，MetaEnv 与一系列 baseline 相比，一致取得 state-of-the-art 表现。

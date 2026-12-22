---
title: 'T-MEM: Version-Aware Evidence Retrieval for Long-Term LLM Agent Memory'
title_zh: T-MEM：面向长时LLM Agent记忆的版本感知证据检索
authors:
- Jinying Xiao
- Bin Ji
- Jianling Li
- Xiaopeng Li
- Shasha Li
- Xiaodong Liu
- Jun Ma
- Luxiang Guo
- Jie Yu
affiliations:
- National University of Defense Technology
arxiv_id: '2612.34037'
url: https://arxiv.org/abs/2612.34037
pdf_url: https://arxiv.org/pdf/2612.34037
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: Agent 长时记忆 · 版本感知检索
tags:
- LLM Agent
- Long-term Memory
- Evidence Retrieval
- Version-aware
- Fact Evolution
one_liner: 通过版本链管理事实演化，结合结构化与语义检索，为长时Agent提供可靠用户状态证据
practical_value: '- 在电商/推荐系统中构建用户画像记忆时，引入版本链机制（确认/并存/取代）管理偏好、属性等事实的演化，避免语义相似但过时的画像干扰推荐。

  - 检索用户状态时采用“结构化约束优先+语义补充”的混合策略：先按槽位、版本状态、时间等过滤，再语义召回，可显著提升上下文相关性和可靠性。

  - 输出置信度信号标识证据不足或不一致，下游可据此触发澄清、降级为规则或使用保守策略，适合在线Agent的高可用设计。

  - 通过事实规范化与源事件打包，保持上下文紧凑且延迟适中，适合实时推荐/对话场景，无需牺牲响应速度换取准确性。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：长时LLM Agent需要从交互历史中重建用户当前状态，但用户信息随时间演化，传统记忆检索偏重语义相关性，常检索到主题相关但已被后续更新取代的过时记录。

**方法关键点**：T-MEM将长时记忆检索重构为“构建可靠证据上下文以推断用户当前状态”。记忆构建阶段：提取事实并规范化，组织成语义槽和事实族，维护版本链指明新事实是确认、并存还是取代旧事实。检索阶段：将查询解析为结构化约束，自适应结合结构化检索与互补语义检索，打包所选事实及其源事件，并提供置信度信号识别证据不足或不一致。

**关键结果**：在LoCoMo和LongMemEval-S两个基准、两个LLM骨干上，T-MEM整体性能最强，相对最强基线最大增益分别达6.3%和18.9%；检索结果更可信，上下文紧凑，延迟适中。消融实验证实版本感知组织与结构化检索均提升证据质量。

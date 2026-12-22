---
title: 'S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed'
title_zh: S1Skills：以检索速度实现 LLM 裁判精度的 Agent 技能选择
authors:
- Lang Lin
- Yang Zhao
- Xinyang Liu
- Chengzhong Wang
- Tianyu Chen
- Mingyuan Zhou
affiliations:
- The University of Texas at Austin
- Virginia Tech
arxiv_id: '2612.33864'
url: https://arxiv.org/abs/2612.33864
pdf_url: https://arxiv.org/pdf/2612.33864
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: Agent 技能选择 · System-I 判别式模型
tags:
- System-I
- Agent Skills
- Skill Selection
- Retrieval
- LLM Judge
- Dual-process
one_liner: 用 System-I 判别式模型在 agent 上下文外筛选技能，达到 LLM judge 准确率且快 31 倍
practical_value: '- 将「工具/技能/知识卡片选择」从执行型 LLM 中解耦：用轻量 System-I 或开源判别式模型做离线候选筛选，主 agent
  只接收少量高置信技能，可显著减少上下文 token 和无关干扰。

  - 离线阶段为每个技能建 profile 和关系图（替代/冲突/前置），在线只对 top-N 候选做 typed judgments（NEED/FEAS/GAIN/CLASH），复杂度不随库规模增长；这套「离线特征+在线判别式重排」可迁移到电商
  agent 的商品工具选择、RAG 召回后重排。

  - 用固定阈值和预算自适应决定交付数量，比 BM25 在同等 hit rate 下少 2/3 技能 token；可借鉴到给推荐/搜索 agent 注入商品卡片或
  query 时，用 F1 标定阈值，降低无关上下文。

  - 不需要为技能定制训练，BM25+hybrid retrieval+判别式筛选即可接近专门训练的 retriever；开源 System-I 模型也能用，说明业务上可以用较小模型替代大模型
  LLM judge，兼顾成本与延迟。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机

LLM agent 通常自己从共享技能库选择技能，但真实库极其 noisy：10k 技能需要约 430k tokens，无法放进上下文；即使能放，无关技能也会让 agent 只加载 27.4% 的相关技能。执行 agent 既选技能又执行任务，这种 selection–execution coupling 在规模化技能库中暴露明显弱点。

## 方法关键点

- **System-I 筛选，System-II 执行**：把技能选择移出 agent 上下文，由快速判别式 System-I 模型读取候选并只交付必要技能。
- **离线安装**：为每个技能建 BM25+dense hybrid 索引；用 System-I 回答 profile 问题（能力、帮助类型、前置依赖、描述一致性）构建 profile；对近邻判断 SUB/LOOK/PRE/CONF 关系，记录替代、冲突等边。
- **在线选择**：先 hybrid retrieval 取 top-N 候选，System-I 并行对每个候选回答 NEED/FEAS/GAIN/CLASH 四个二元问题；通过阈值后按检索顺序、预算和关系图跳过替代/冲突技能。
- **执行中补充**：当命令失败、出现新文件类型或切换 subgoal 时，判断是否出现未覆盖需求，并在预算内再次选技能。
- 复杂度固定：只读固定数量候选，时间不随库规模增长。

## 关键结果

在 SkillsBench 87 个 task、10,000 技能库上，S1Skills + Jev 的 Top-1 准确率 74.7%，与 LLM judge 持平，但快 31 倍（0.43s vs 13.4s），比 BM25 高 15 个百分点，比训练过的 SkillRouter 快 1.4 倍；端到端 reward 相比 agent 自己搜索在两个 agent 模型上分别提升 18% 和 23%。自适应数量时，用约 1/3 技能 token 达到与 BM25 相近 hit rate。开源 System-I 模型 Kev-27B/d3 也能达到 73.6% Top-1。

最值得记住的一句：**技能/工具选择不必让执行 agent 自己做；用 System-I 判别式模型对候选做类型化判断，可以在检索速度下达到 LLM judge 精度。**

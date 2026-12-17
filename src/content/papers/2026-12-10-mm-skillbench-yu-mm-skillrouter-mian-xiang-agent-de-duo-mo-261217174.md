---
title: 'MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills
  for Agents'
title_zh: MM-SkillBench 与 MM-SkillRouter：面向 Agent 的多模态技能基准与路由
authors:
- Siqi Wan
- Jingwen Chen
- Yehao Li
- Yingwei Pan
- Ting Yao
- Tao Mei
affiliations:
- University of Science and Technology of China
- HiDream.ai Inc.
arxiv_id: '2612.17174'
url: https://arxiv.org/abs/2612.17174
pdf_url: https://arxiv.org/pdf/2612.17174
published: '2026-12-10'
collected: '2026-12-17'
category: Agent
direction: 多模态 Agent 技能路由与评测
tags:
- Multimodal Agents
- Skill Routing
- Benchmark
- Multimodal Retrieval
- Tool Use
one_liner: 提出首个多模态技能路由基准与模型，用视觉技能卡+文本schema提升 Agent 技能选择准确率
practical_value: '- 在电商/广告 Agent 工具选择中，将工具/技能描述从纯文本升级为“视觉卡片+结构化 schema”，可捕捉商品图、活动海报等视觉语义，提升工具检索准确率。

  - 两阶段路由（粗检索+重排）适合工具库较大的场景：先用轻量多模态表示召回 topK，再用精细匹配重排，平衡延迟与精度。

  - 构建评测集时，可筛选需要视觉上下文的 query 并合成图像输入，专门验证多模态 Agent 在推荐/搜索任务上的鲁棒性。

  - 若业务中有大量带图的 SOP/技能/API，可考虑用多模态 embedding 联合文本 schema 训练统一表示，直接服务下游任务分发。'
score: 7
source: arxiv-cs.MM
depth: abstract
---

## 动机
现有 skill routing 把技能编码为纯文本表示再检索，多模态任务中丢失视觉上下文，导致技能选择不准。缺少多模态技能路由的 benchmark 和方法。

## 方法关键点
- 构建 MM-SkillBench：34,421 条多模态技能训练样本 + 500 条评测查询，覆盖 13 类。
- 每个技能配备 visual skill card、文本 summary 和 schema，结构化意图、输入、输出、约束、执行流、视觉语义，增强检索友好性。
- 识别需要多模态查询的技能样本（截图、视觉示例、图像观察），合成对应带图查询。
- 提出 MM-SkillRouter：先用多模态技能表示检索候选，再重排做细粒度 query-skill 匹配。

## 关键结果
Hit@1 达 69.8%，较基线相对提升 24.2%；验证多模态技能表示对技能路由的增益。

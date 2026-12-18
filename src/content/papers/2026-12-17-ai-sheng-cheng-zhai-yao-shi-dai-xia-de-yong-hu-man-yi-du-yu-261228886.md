---
title: User Satisfaction Prediction in the Era of AI-Generated Summaries at NAVER
title_zh: AI 生成摘要时代下的用户满意度预测：NAVER 案例
authors:
- Jina Lee
- Young-In Song
- Jung Ah Park
- Hee-Cheol Seo
- Tetsuya Sakai
affiliations:
- Waseda University
- Naver Corporation
arxiv_id: '2612.28886'
url: https://arxiv.org/abs/2612.28886
pdf_url: https://arxiv.org/pdf/2612.28886
published: '2026-12-17'
collected: '2026-12-18'
category: Eval
direction: LLM 搜索会话满意度评判
tags:
- LLM Judge
- Search Satisfaction
- User Behavior Logs
- AI-generated Summaries
- Session-level Prediction
one_liner: 用 LLM judge 仅凭行为日志预测搜索会话满意度，QWK 0.484，滚动深度和 AIB 使用是关键信号
practical_value: '- 将会话/用户路径压缩成结构化行为卡片（每步 query、块状态四分类：never_on_screen/passed/considered/used、滚动深度、停留时长、打开内容摘要）作为
  LLM prompt，工程上可低成本从日志生成，无需额外埋点，适合在电商推荐/搜索场景批量推断满意度。

  - 在点击不可靠的形态（如 AI 摘要、商品卡直接满足需求）中，加入滚动深度和“是否使用 AI 摘要”等信号，LLM 能捕捉点击无法反映的放弃/满足差异；可参考四状态划分编码曝光与交互，提升用户体验评估的敏感度。

  - 用温度 0 的轻量 LLM（如 GLM-5.3-Flash）跑两次取平均，成本低且能降低非确定性；生产环境可用类似方案做无标签的用户体验监控和问题定位。

  - 按 query 频率或流量分层分析满意度，能暴露长尾/冷启问题：论文发现 hard tail 满意度显著更低，电商长尾商品或小众 query 的搜索体验可类比改进。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：NAVER 自 2025 年 3 月起在搜索结果顶部展示 AI Briefing (AIB)，用户无需点击即可获得答案，导致满意离开和放弃离开在日志中留下相同痕迹，点击类指标失效。平台需要从行为日志推断会话级满意度，但现有方法（TRUE、CLUE）依赖显式反馈，无法应用于生产日志。

**方法关键点**：
- 用户研究：109 名 NAVER 员工，通过 Whale 浏览器扩展记录 1,523 个搜索会话，包含滚动、点击、停留、文本选择、AIB 全文、SERP 块信息；参与者打 5 分满意度标签。
- 会话卡片：将日志压缩成每 query 一步的 JSON，记录 query、最深滚动、每个结果块的类型/排名/状态（never_on_screen/passed/considered/used）、AIB 文本、打开文档等，剔除可能泄露 ground truth 的信息。
- LLM judge：GLM-5.3-Flash，temperature 0，每个 card 跑两次取平均；prompt 只包含行为与内容，不包含任何显式反馈。

**关键结果**：
- 与参与者标签的 QWK 为 0.484（moderate agreement），accuracy 0.429，87.3% 预测差距 ≤1；任务间一致性相近。
- 行为关联：滚动深度越深满意度越低（顶部 4.37 vs 底部 3.30）；使用 AIB 的会话满意度更高（4.18 vs 3.60）；打开文档越多满意度越低。
- 生产日志 21,258 会话直接运行，满意度随 query 频率从 head 到 hard tail 下降（4.05→3.59），93% 被判定为 resolved。

**最值得记住的一句话**：在 AI 摘要时代，点击信号失真，LLM 可以仅凭结构化行为日志推断会话级满意度并输出可解释原因，为平台定位用户痛点提供规模化方案。

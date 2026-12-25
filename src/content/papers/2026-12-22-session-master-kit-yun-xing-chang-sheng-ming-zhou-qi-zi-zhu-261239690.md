---
title: 'Session Master Kit: Running a Long-Lived Autonomous Loop'
title_zh: Session Master Kit：运行长生命周期自主循环
authors:
- Leszek Sliwko
affiliations:
- Standard Chartered Bank
arxiv_id: '2612.39690'
url: https://arxiv.org/abs/2612.39690
pdf_url: https://arxiv.org/pdf/2612.39690
published: '2026-12-22'
collected: '2026-12-25'
category: MultiAgent
direction: Agent 多智能体长时自主运行编排
tags:
- autonomous agents
- long-running loop
- context management
- multi-agent orchestration
- token efficiency
one_liner: 开源协调套件以主会话+账本+索引+模型分层维持编码 Agent 长时自主循环并压低上下文成本
practical_value: '- 借鉴 append-only ledger 做跨 session 的决策持久化：在电商 Agent 工作流（选品、投放、活动策划）中把任务、问题、人工确认都写入事件账本，compaction
  或切模型后仍可恢复状态，避免只靠对话摘要。

  - 用 compaction hook 控制摘要时机：确保 master/handover 快照已落盘再压缩上下文，防止未完成决策丢失；可推广到长流程客服或推荐解释
  Agent。

  - 用 search index 替代长上下文：对商品库、活动规则、代码/配置建索引，按需取回，实测文档检索少 19% 文本、代码少 61%，能显著降低每请求
  token 与成本。

  - 模型分层与独立评审：例行步骤用便宜模型，规划/评审用强模型；设置独立 reviewer agent，盲测单次评审优于联合评审，适合上线前的推荐文案/策略质量把关。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：编码 Agent 会连续运行数小时，但 context window 满后压缩或新开会话会丢失细节，且长上下文使后续每一步请求成本变高。长时自主循环需要决策跨压缩、重启、provider 切换仍持久，同时控制上下文体积。

方法关键点：Session Master Kit 采用一个长生命周期 master session 做规划与评审，多个 provider 的 worker agent 执行修改，人类做最终决策。决策持久化依靠 append-only ledger 保存任务、问题与答案；compaction 可被 hook 阻止，直到 master 的 handover note 更新，避免丢状态。Token 管理通过 context limits、短 start load、search index、model tiers 实现：用索引按需取回文档/代码，减少每请求处理的全量文本。另有独立 reviewer agent 做发布前缺陷与测试缺口审查。

关键结果：一名开发者在 4 个项目中使用，快照时 1,498 个任务中 1,409 个完成；主会话平均每请求上下文从约 380k tokens 降到 185k tokens；索引检索文档比 agent 自身文本搜索少 19% 文本，代码少 61%；21 个 review jobs 首轮报告 331 个候选缺陷与缺失测试，盲测中单次评审发现多于联合评审。

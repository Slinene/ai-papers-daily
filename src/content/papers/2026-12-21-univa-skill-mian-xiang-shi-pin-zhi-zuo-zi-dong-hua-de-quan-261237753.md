---
title: 'UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation'
title_zh: UniVA-Skill：面向视频制作自动化的全栈 Agent 工具链
authors:
- Minghui Guo
- Linghao Liu
- Meng Luo
- Bobo Li
- Hao Fei
affiliations:
- National University of Singapore
- University of Oxford
arxiv_id: '2612.37753'
url: https://arxiv.org/abs/2612.37753
pdf_url: https://arxiv.org/pdf/2612.37753
published: '2026-12-21'
collected: '2026-12-29'
category: Agent
direction: Agent 全栈视频制作自动化
tags:
- Agent
- Video Generation
- Workflow Automation
- Human-in-the-loop
- MCP
one_liner: 把视频制作知识封装为 99 Skills + 7 Pipelines，用计划审批与执行绑定实现可问责的商业级视频 Agent
practical_value: '- 复杂生成任务（如电商广告短片）可借鉴 Skill-to-Workflow Planning：将 brief 拆成可审核 storyboard，并冻结每镜
  prompt 作为执行契约，避免多镜头风格漂移。

  - Approval-Bound Execution 给所有工具调用加版本校验，只有与人工批准计划一致的 media call 才能执行，适合需要合规/品牌安全的生产流程。

  - 三层封装（Skills/Pipelines/MCP tools）把领域知识与底层模型工具解耦，可迁移到商品图/视频生成 Agent，便于团队维护和工具替换。

  - 完整执行日志（含每步工具调用与结果）用于失败定位，例如定位到 12.75s 切镜错误，推荐系统里也可用类似 trace 审计生成链路。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：视频模型单 prompt 难以产出商业可用的成片，商业制作必须遵循 brief、保持跨镜头制作一致性，并在交付后可问责、可编辑。

**方法关键点**：
- 发布开源全栈 harness，为 UniVA Plan-Act agent 提供生产级支持：99 个 Skills、7 条 Pipelines、覆盖 33 个媒体工具。
- 一套协议同时服务 coding agents、可恢复服务与 Web 时间线编辑器。
- 两个核心机制：
  1. Skill-to-Workflow Planning：把 brief 转为可审核 storyboard，生成带 frozen prompts 的执行契约，并对输出做检查。
  2. Approval-Bound Execution：只有当 media call 与人类批准的 plan 版本一致时才允许执行。

**关键结果**：在两组 Seedance 2.5 对照实验中，计划影片满足 16/16 条 brief 标准，直接生成只满足 11/16；只有计划影片展现了跨剪辑追逐和摄像机进入面馆等连续叙事。同一执行记录还能定位失败：12.75s 处追逐片在连续摄影机移动中切镜，而计划与请求都明确要求连续。

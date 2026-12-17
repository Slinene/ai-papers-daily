---
title: 'CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents'
title_zh: CyberMaze：自动为 AI 智能体构建多主机 CTF 场景
authors:
- Giovanni Dettori
- Matteo Boffa
- Danilo Giordano
- Marco Mellia
- Than Bui Minh
- Dario Rossi
affiliations:
- Politecnico di Torino
- Huawei Technologies France
arxiv_id: '2612.27096'
url: https://arxiv.org/abs/2612.27096
pdf_url: https://arxiv.org/pdf/2612.27096
published: '2026-12-16'
collected: '2026-12-17'
category: Eval
direction: 多主机 CTF 评估 · Agent 行为分析
tags:
- CTF
- LLM Agents
- Penetration Testing
- Multi-Host
- Benchmark
- Evaluation
one_liner: 自动组装多主机 CTF 迷宫，揭示单目标成功高估智能体跨主机利用能力
practical_value: '- 多步 Agent 任务评估：单步/单目标成功不能代理端到端成功率。电商搜索/推荐 Agent 可以借鉴 CyberMaze
  的“隔离 vs 组合”设计，在评测集中嵌入多跳依赖、分支干扰与阻塞路径，量化鲁棒性。

  - 自动生成变体环境：用 LLM 自动生成拓扑/流程变体（如候选集注入噪声、调整前置条件）可低成本扩充回归测试集，覆盖线上长尾场景。

  - 执行 trace 分析：完整采集 Agent 每一步动作与环境反馈，用于定位失败发生在规划、工具调用还是信息时序问题，指导针对性优化。

  - 信息到达时序控制：若 Agent 提前拿到尚未可用的信息（如用户画像、候选 query）可能干扰决策，可设计资源可见性状态机或延迟注入机制。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

**动机**
单目标 CTF 基准难以反映 LLM 渗透测试智能体跨主机的组合探索与利用能力，尤其在多跳访问依赖与干扰环境下。

**方法关键点**
CyberMaze 框架自动将现有漏洞环境转换为可复用 CTF 挑战，组装成多主机迷宫，支持可配置拓扑与访问依赖，并同时采集智能体与环境的执行 trace。用 DeepSeek V4.1 Flash 从 50 个漏洞环境生成 CTF 挑战，以 OpenCode 同模型评估。控制变量测试中，智能体会写脚本自动化重复遍历与利用、避免环路、遇阻回溯；诱饵主机增加探索成本；过早发现凭据（尚未可达对应主机）会阻碍脚本化遍历。为测试综合能力，选取隔离中稳定解决的 4 个目标嵌入异构迷宫，通过侧枝增加规模但保留原始访问依赖。

**关键结果**
隔离成功 12/12，10 主机迷宫降至 10/12，30 主机迷宫仅 4/12。20 次失败运行中有 13 次已到达 flag 主机，说明单目标成功会高估跨主机的实际可靠性。

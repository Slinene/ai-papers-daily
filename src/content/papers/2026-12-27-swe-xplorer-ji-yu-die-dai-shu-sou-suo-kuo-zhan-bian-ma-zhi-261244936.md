---
title: 'SWE-Xplorer: Scaling Coding Agents through Iterative Tree Search'
title_zh: SWE-Xplorer：基于迭代树搜索扩展编码智能体
authors:
- Mahir Labib Dihan
- Mohammed Eunus Ali
- Md Rizwan Parvez
affiliations:
- Department of Computer Science and Engineering, Bangladesh University of Engineering
  and Technology (BUET)
- Faculty of Information Technology, Monash University
- Qatar Computing Research Institute (QCRI)
arxiv_id: '2612.44936'
url: https://arxiv.org/abs/2612.44936
pdf_url: https://arxiv.org/pdf/2612.44936
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: Agent 测试时扩展 · 迭代树搜索
tags:
- test-time scaling
- tree search
- coding agent
- SWE-bench
- LLM agent
- search budget
one_liner: 迭代树搜索框架随迭代数提升代码修复率，并在 SWE-bench 上以更低成本超越 SWE-Search
practical_value: '- 对“候选生成 + 可验证奖励”的任务（如 SQL 生成、search query 改写、广告文案优选），可套用“迭代树搜索
  + 状态合并”：把相同中间状态的分支合并，只在有差异处继续探索，能显著节省 LLM API 调用与耗时（本工作相对 SWE-Search 省 64.9% 成本、32.2%
  时间）。

  - 工程上不要盲目给 Agent 增加 step 或 branch 数；采用“多轮迭代 + 路径打分剪枝”，每轮保留高分路径、下一轮继续扩展，比等量预算单轮展开更有效。

  - 最终选择用锦标赛（tournament）而非简单取 top-1，适合评估噪声大、单一 reward 不稳定场景；已有单轨迹 Agent 可低成本包一层 tree
  search 提升成功率。

  - 若业务 agent 中间状态可哈希/可比较，先聚合相同状态再打分，能避免同质分支浪费预算；该方法不依赖模型结构，只要求可验证的中间结果。'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
单轨迹编码 Agent 只能沿一条路径推进，难以对比不同修复假设、回退早期决策；直接增加 step 或 branch 数也不一定提升修复率。

### 方法
SWE-Xplorer 用多轮迭代树搜索分配测试时计算：每轮探索多条备选路径；对到达相同代码状态的路径做信息合并；用路径打分指导本轮探索，并选出最有希望的路径进入下一轮；搜索结束后用锦标赛选出最终 patch。

### 关键结果
在 SWE-bench Verified（gpt-5-mini）上，迭代数从 3 增到 5，SWE-Xplorer 的 resolved rate 从 54.6% 升到 61.4%；SWE-Search 同期只从 54.2% 升到 54.8%。相比 SWE-Search，API 成本低 64.9%，平均运行时间低 32.2%；其 resolved rate 高于 Claude Code 和 OpenHands，且成本更低。相对单轨迹 backbone mini-SWE-agent，在三个模型、SWE-bench Verified 与 Multilingual 上均有提升。

---
title: 'MosaicRec: Diagnosing Specification Grounding and Set Construction in Recommendation
  Agents'
title_zh: MosaicRec：诊断推荐 Agent 的规范落地与集合构造
authors:
- Zhiyi Shi
- Xi Zhu
- Kwan Kin Chan
- Weijing Cheng
- Ze Chen
- Colin Zhuge-Mao
- Bingxuan Li
- Yuyang Ye
- Shichao Zhu
- Jimeng Sun
affiliations:
- Harvard University
- University of Illinois at Urbana-Champaign
- Rutgers University
- TikTok Inc.
arxiv_id: '2612.31020'
url: https://arxiv.org/abs/2612.31020
pdf_url: https://arxiv.org/pdf/2612.31020
published: '2026-12-18'
collected: '2026-12-21'
category: Agent
direction: 推荐 Agent 可执行评测与归因
tags:
- Recommendation Agents
- Benchmark
- Specification Grounding
- Set Construction
- CP-SAT
- Evaluation
one_liner: 用可执行规范与 CP-SAT 把推荐 Agent 的规范落地和集合构造拆开诊断
practical_value: '- 在 Agent 推荐链路中强制模型先输出结构化 specification（如 `tags(b) ∋ top_tag(H)`、`count(ratings≤16)≥3`），再做集合构造；这层中间表示可做线上审计、回归测试，并把
  bad case 归因到“约束理解问题”还是“组合搜索问题”。

  - 用 CP-SAT 或规则引擎承担集合级约束（author/genre caps、diversity、long-tail quota），不要靠 item-wise
  排序；可在重排层对候选池做 final compliance check，或对 proposed set 做 deterministic replay。

  - 不要无条件把 LLM 构造器替换为 exact solver：对强模型，exact execution 会损失其用原始请求和工具从 unsafe spec
  恢复的能力；落地建议先做 spec safety 校验，safe 走 solver，unsafe 触发 LLM 重解析/修订。

  - 建立内部 gold-spec 构造 benchmark，隔离 grounding 与 construction；若模型在 gold spec 下仍失败，优先优化约束组合/搜索能力，而不是继续调
  prompt 或工具召回。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：现代推荐 Agent 要组合用户历史、商品目录和工具满足自然语言请求，难点在于集合级约束（作者配额、多样性、长尾等）不能靠 item-wise 打分替代；只看端到端成功会混淆“约束理解错误”和“组合搜索失败”。

**方法关键点**：
- MosaicRec 将 post-retrieval 流程拆为 specification grounding 和 set construction；每个任务有隐藏 gold spec，历史/目录只能通过工具访问；请求由 spec 生成，单一可执行语义。
- Goodreads/Amazon 各 100 dev + 900 test；每个任务 60 候选、3-8 件，CP-SAT 证明可解。
- 四格交叉评估：E2E / Pred+Solver / Gold+LLM / Gold+Solver；spec safety 通过 CP-SAT 反例搜索判定，unsafe 归因 grounding，safe 下失败归因 construction。
- 另有 paired solver replay：缓存同一 predicted spec，分别由模型和 CP-SAT 执行，精确测量 exact execution 的净收益。

**关键结果**：Goodreads E2E CSR：Qwen3-32B 0.503、Gemma 4 31B 0.792、GPT-4o-mini 0.258、GPT-4o 0.429、GPT-5.6-sol 0.874；Amazon 同趋势。Gold+LLM 显示 Gemma 0.976 vs Qwen 0.677，同尺寸模型构造能力差 29.9pp，GPT-5.6-sol 达到 1.000。Paired replay 中 exact execution 对 Qwen/GPT-4o/GPT-4o-mini 有正收益，对 GPT-5.6-sol 为负；强模型能在 unsafe spec 下用原始请求和工具恢复合规答案，solver 执行会阻止这种恢复。

**最值得记住的一句**：显式可验证规范使失败可归因，但 exact execution 不是通用最优，应先验证 spec safety 再决定是否交给 solver。

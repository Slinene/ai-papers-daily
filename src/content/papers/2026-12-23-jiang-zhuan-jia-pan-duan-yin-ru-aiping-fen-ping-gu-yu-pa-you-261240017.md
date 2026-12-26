---
title: 'Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and
  Hill-Climbing Spreadsheet Agents'
title_zh: 将专家判断引入AI评分：评估与爬山优化电子表格Agent的元评分标准
authors:
- Erica Martin
- Hosein Hasanbeig
- Austin Z. Henley
affiliations:
- Microsoft
arxiv_id: '2612.40017'
url: https://arxiv.org/abs/2612.40017
pdf_url: https://arxiv.org/pdf/2612.40017
published: '2026-12-23'
collected: '2026-12-26'
category: Eval
direction: LLM评估标准与Agent爬山优化
tags:
- LLM grader
- rubric design
- agent evaluation
- hill-climbing
- meta-rubrics
- spreadsheet agents
one_liner: 提出元评分标准以纠正LLM评分器偏差，避免爬山优化放大错误，并验证于电子表格Agent
practical_value: '- 评估rubric设计要显式标准、证据可见，否则LLM评判者与专家分歧大；可定期让领域专家审计grader，尤其涉及用户意图和可信度场景。

  - 把rubric视为可修订基础设施：建立meta-rubrics（程序性原则+质量宪法），上线前检查任务rubric是否过度规范、是否覆盖可读性/可信度等全局质量。

  - 爬山/RL优化对rubric错误有放大效应：优化前要验证rubric判定分布，监控低质量高评分样本，必要时引入整体人工信任指标作为guardrail。

  - 对电商/广告Agent：除单项任务成功，要检查输出可读性、披露、用户意图符合度；可在prompt加入质量宪法类硬约束（如不可生成误导内容）。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

动机：Rubric-guided LLM grader 既当裁判又当爬山优化目标，如果 rubric 编码了错误的“质量”观念，优化会放大错误。作者在 UXBench（电子表格 Agent 评估）中发现 LLM 评分与人类专家判断存在显著分歧。

方法关键点：对 5 位金融专家审计 LLM grader 在 3 个场景 75 个维度级判断。专家在标准明确、证据可见时认可 24/25；但整体信任评分低，如一张可读性差的表格通过了 4/5 维度，专家中位信任仅 1/5。作者据此提炼出 meta-rubrics：9 条程序性原则（覆盖标准撰写、证据、范围、聚合、解释）和任务特定“质量宪法”。修订后 rubric 重评重建输出为 6/7，原 rubric 仅 4/7。在 23 个任务 rubric 中修复过度规范，22 个添加了质量检查。然后比较两个爬山循环优化 mini-SWE-agent。

关键结果：两种 rubric 都能提升 held-out 成功率，但仅用原 rubric 爬山时，不可读输出通过比例从 8% 升到 21%；修订 rubric 未出现此问题。作者主张评估器应被视为可修订基础设施，通过专家审计和 meta-rubrics 持续修正。

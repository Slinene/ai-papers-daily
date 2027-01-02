---
title: 'What Top-10 Checks Miss: Calibrating Retriever Upgrades Across Context Budgets'
title_zh: Top-10 检查遗漏：跨上下文预算校准检索器升级
authors:
- Muhammad Aimal Rehman
- Chi-Kuang Yeh
affiliations:
- Georgia State University
arxiv_id: '2612.49490'
url: https://arxiv.org/abs/2612.49490
pdf_url: https://arxiv.org/pdf/2612.49490
published: '2026-12-30'
collected: '2027-01-02'
category: Eval
direction: 检索升级校准 · 跨上下文预算
tags:
- retriever upgrade
- conformal risk control
- negative flips
- context budget
- retrieval evaluation
one_liner: 用 conformal risk control 在 query 级校准新旧 retriever 切换，避免小 context budget
  下被 top-10 评估掩盖的负翻转
practical_value: '- 在检索/推荐系统升级时，不要只看 top-10 或整体 recall：按不同下游 context budget（如搜索 top3、广告
  top2、RAG top5）分别记录负翻转，特别关注旧模型能命中但新模型在更浅位置丢失的 query。

  - 可采用 query 级 fallback 策略：对候选新模型存在 regression 的 query 回退到旧 ranking，用 conformal risk
  control 设定全局风险预算，避免下游小 budget 应用被劣化。

  - 在同时服务多个截断深度的统一排序服务中，可存储新旧模型分数并用校准阈值在线决策每个 query 用哪套排序，比简单整体切换更稳健。

  - 评估框架中加入多截断联合指标（如 P@1/P@3/P@10 的 regret），能提前发现“平均提升但局部翻车”的升级，减少线上投诉。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**
检索器升级可能在平均指标上提升，但会把部分 query 的相关证据从较浅排名移到较深位置，导致下游上下文预算小的应用（如 QA 只用前 3 条）丢失原本可用的相关文档。传统 top-10 评估看不出这类回归。

**方法关键点**
- 把同一 ranking 服务给不同 context budget 的下游应用，设定 query 级选择策略：在 incumbent（旧）和 candidate（新）ranking 之间二选一。
- 用 conformal risk control 校准切换策略，把“任何已评估深度上的损失”（即负翻转）作为风险，控制在预设 α。
- 在 Natural Questions 上联合校准多个 cutoff，而不是只在最大 cutoff 评估。

**关键结果**
- 仅在最大 cutoff 评估会漏掉大多数小 budget 下的回归。
- 联合校准相比随机切换，在相近观察风险下保留更多检索效用；但经验风险略超目标。
- 在 QA 探索实验中，策略相比无限制替换保留了更多原先正确的答案，同时保留大部分精度提升。

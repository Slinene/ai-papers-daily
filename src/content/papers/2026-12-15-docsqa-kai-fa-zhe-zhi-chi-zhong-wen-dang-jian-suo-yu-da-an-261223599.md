---
title: 'DocsQA: A Benchmark for Documentation Retrieval and Answer Coverage in Developer
  Support'
title_zh: DocsQA：开发者支持中文档检索与答案覆盖基准
authors:
- Fangze Xu
- Yukai Song
- Siqi Qi
affiliations:
- Independent Researchers
- Department of Electrical and Computer Engineering, University of Pittsburgh
arxiv_id: '2612.23599'
url: https://arxiv.org/abs/2612.23599
pdf_url: https://arxiv.org/pdf/2612.23599
published: '2026-12-15'
collected: '2026-12-17'
category: Eval
direction: RAG 检索与 Agent 评估基准
tags:
- DocsQA
- Retrieval
- Answer Coverage
- Token Usage
- Benchmark
- Agent
one_liner: 统一评估文档检索、答案覆盖与 token 消耗的开发者支持基准，覆盖 467 个真实问题与 4860 个文档页
practical_value: '- 评估客服/商品文档 Agent 时，同时监控页面召回、答案覆盖与 token 消耗，避免只优化检索命中率但答案漏关键步骤。

  - 将用户问题显式拆解为 answer requirements（例如退换政策中的资格、时限、操作步骤），再让 LLM 判断生成答案是否逐项覆盖，便于离线自动评分。

  - 为文档库建立索引搜索（如向量/倒排索引）相比 filesystem 逐文件读取，可节省约 59-60.5% 运行时 token，成本敏感业务应优先做索引。

  - 在多文档知识库场景，单页相关不等于答案充分，建议定期人工评审（如 3 轮评审、74% 一致性）发现知识缺口。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：开发者支持 agent 需要从产品文档中找到答案并解释条件和步骤。仅看检索页面是否相关，无法判断答案覆盖了哪些必要步骤，也无法衡量 token 开销。

方法：构建 DocsQA 基准，连接 467 个来自 GitHub Discussions 的真实问题、4,860 个文档页、601 个标准化 question–page 标签，以及 1,926 个模型生成的 answer requirements。在两种搜索设置下评估 5 个静态检索器，并在 1,401 个 episodes 上用共享生成模型比较 3 个 agent。

关键结果：两个带索引搜索的 agent 比 filesystem agent 少用 59.0–60.5% 运行时 token；平均加权答案覆盖率为 71.1%–72.2%；所有成对 95% 置信区间的覆盖差异均包含零；对 50 个文档包的 3 轮重复评审中，150 次判断有 111 次（74.0%）认为提供的页面足够回答该问题。结论：页面召回、答案覆盖和 token 消耗应分开测量，单一指标会掩盖检索与生成环节的不同缺陷。

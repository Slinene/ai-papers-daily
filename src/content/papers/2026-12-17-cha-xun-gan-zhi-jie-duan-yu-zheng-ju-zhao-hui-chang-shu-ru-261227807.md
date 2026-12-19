---
title: Query-Aware Truncation and Evidence Recall for Long Inputs
title_zh: 查询感知截断与证据召回：长输入溢出策略
authors:
- Engin Deniz Dogu
- Adarsh Vatsa
- William Eiers
affiliations:
- Stevens Institute of Technology
arxiv_id: '2612.27807'
url: https://arxiv.org/abs/2612.27807
pdf_url: https://arxiv.org/pdf/2612.27807
published: '2026-12-17'
collected: '2026-12-19'
category: Eval
direction: 长上下文评估 · 截断策略
tags:
- long-context
- truncation
- evidence recall
- query-aware
- evaluation
one_liner: 查询感知截断按问题相关性保留原序块，在AA-LCR与MRCR上显著恢复中间截断损失
practical_value: '- 处理超长输入（用户长期行为序列、Agent 对话历史、检索出的商品/文档）时，不要按位置机械地中间截断，应基于当前 query
  或候选商品做相关性打分，保留最相关 chunk 并维持原始顺序，可显著减少证据丢失。

  - 工程实现可采用论文的 fusion recipe：先合理分块，再按预算 packing，最后用 query-aware 排序选块；即使缺少 query 相关度，仅分块+packing
  也有部分收益。

  - 在离线评测或在线 A/B 中，如果涉及截断/溢出，应记录并报告截断策略与 evidence recall，否则模型能力、thinking 模式等改动会被截断偏差扭曲，无法公平比较。

  - 对 RAG/Agent 超长上下文管理，可以把 evidence recall 作为截断策略的离线指标，用于调 chunk 大小、topK 等，而不只看最终任务得分。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：长输入超过上下文窗口时，常见长上下文评测采用中间截断，仅按位置保留文本，不报告截断后的证据召回率，导致分数混合了截断策略与模型能力；与检索对比时输入无法完整读取，掩盖了截断真实损失。

**方法关键点**：提出 query-aware truncation，在相同 token 预算下，按 chunk 与问题的匹配度保留最相关 chunks，并维持原始顺序；固定配置 fusion recipe 结合 chunking、packing 与 query 相关排序。在 AA-LCR、MRCR v2、LongBench-v2 三个基准上测试，窗口 32K–262K，最大输入 1.06M tokens，模型为 Qwen3.6-35B-A3B 与 DeepSeek-V4-Flash。

**关键结果**：fusion recipe 在 AA-LCR 和 MRCR 的每个窗口均显著优于中间截断，恢复大部分损失；LongBench-v2 上中间截断本身损失小，增益不显著。仅按无关 query 的排序增益更低，但在 AA-LCR 上 chunking+packing 本身也有帮助。MRCR 上，只要保留了目标 passage，性能与围绕该 passage 构建的 prompt 相当，说明差距来自证据召回而非阅读能力。启用 thinking 和第二模型后，MRCR 每个窗口（32K–128K）及 AA-LCR 32K 上增益仍显著。中间截断还扭曲比较：12/18 模型-窗口对中 thinking 在中间截断下增益小于 fusion recipe；MRCR 64K 时，thinking 对中间截断分数改变≤2分，而对 fusion recipe 提升 9 和 15 分。评测应报告溢出策略及证据召回。

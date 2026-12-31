---
title: 'TitleBridge: Recovering Missing Documents for Two-Hop Retrieval with Title
  Mentions'
title_zh: TitleBridge：利用标题提及恢复双跳检索缺失文档
authors:
- Xiao Yue
affiliations:
- Oakland University
arxiv_id: '2612.45681'
url: https://arxiv.org/abs/2612.45681
pdf_url: https://arxiv.org/pdf/2612.45681
published: '2026-12-28'
collected: '2026-12-31'
category: RAG
direction: RAG 多跳检索 · 标题提及恢复
tags:
- Multi-hop Retrieval
- Title Mentions
- Document Reranking
- Query Expansion
- RAG
one_liner: 扫描 top-3 检索结果中的规范标题并双向重排，零训练恢复双跳缺失文档
practical_value: '- 在电商/内容库有规范标题或商品 ID 时，可对初始召回 top-k 结果中出现的完整标题做精确匹配扩展，从当前文档文本中桥接出被提及但未召回的关联实体，几乎零成本。

  - 对双跳关联场景（如搭配、互补、同系列商品推荐），用双向提及计数重排候选，并在最终输出中预留少量槽位给桥接实体，能显著提升关联覆盖而不引入训练或 NER。

  - 工程上延迟极低（2.63ms 后处理），适合在线；但若输出结果数很少（如 top5）且需要更完整两跳集合，可考虑与图游走方法结合，按场景权衡。

  - 效果集中在两跳关联，深链增益有限；业务中优先用于两实体直接关联的召回补全，避免复杂图计算。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：多跳问答需组合多文档证据，但标准检索器仅对问题打分，容易遗漏仅通过其他文档提及的实体。若集合中的文档有规范页面标题，标题提及可零成本桥接缺失文档。

方法关键点：
- 扫描混合检索器 top-3 结果中的完整页面标题；
- 用双向提及对候选进行重排；
- 最多预留 2/10 输出槽位给链接页面；
- 无需训练、生成模型、NER 或图传播。

关键结果数字：
- MuSiQue 2363 题 top-10 完整文档覆盖率较 in-pool title reranker 提高 5.80 pp（95% CI [3.86,8.07]）；
- 完整 supporting-paragraph 覆盖从 17.22% 升至 23.15%；
- 在 1199 个两跳问题上，完整文档覆盖从 39.95% 升至 53.21%；三/四跳增益小；
- HotpotQA held-out 492 题：86.38% → 92.68%；
- 后处理中位延迟 2.63ms，远低于标题锚定图游走的 134.14ms；但图游走在只返回 top5 时两跳集合更完整。

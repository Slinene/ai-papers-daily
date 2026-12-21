---
title: 'IMPRINT: Rethinking Retrieval for Long-Term Conversational Agent Memory'
title_zh: IMPRINT：重新思考长期对话代理记忆的检索
authors:
- Yilin Zhang
- Chunyu Wei
- Yueguo Chen
affiliations:
- Renmin University of China
arxiv_id: '2612.30095'
url: https://arxiv.org/abs/2612.30095
pdf_url: https://arxiv.org/pdf/2612.30095
published: '2026-12-18'
collected: '2026-12-21'
category: Agent
direction: Agent 长期记忆检索 · 稀疏匹配
tags:
- Agent Memory
- Sparse Retrieval
- IDF
- Token Profile Table
- Conversational AI
one_liner: 用IDF加权精确token匹配替代dense embedding，作为长期对话记忆检索原语，无训练无GPU大幅提升召回
practical_value: '- 在电商导购/客服 Agent 中，用户历史提到的商品名、品牌、人名、日期等 rare token 是召回关键，可以用 IDF
  加权的精确 token 匹配作为第一路召回，替代或补充 dense embedding，无需训练，CPU 即可运行，显著降低 GPU 成本。

  - Token Profile Table 可以增量构建，不需要重新处理历史会话，适合在线流式场景；同时它既能做倒排索引，又能驱动记忆合并，合并规则可用 IDF
  加权 embedding 的 cosine 相似度做近重复检测，合并后按深度排序置前，优先占用生成模型注意力，提升事实型 QA 效果。

  - 要注意 BM25 在 session 级直接使用效果差，必须先做 IDF 加权或切到 turn 级；论文证明 IDF 加权的精确匹配对检索单元长度不敏感，因此可以在
  session 级聚合而不丢失 turn 级精度，适合长对话记忆。

  - 若业务已有 dense retriever，可以按 α=0.3 的比例混合稀疏和 dense 分数，稀疏通道作为 drop-in 补充，不需要改动原有架构。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：长期对话 Agent 的记忆召回，现有系统虽然结构各异（层级摘要、知识图谱、树等），但检索阶段都使用 dense embedding 按 cosine 相似度排序。问题在于 dense embedding 会把用户历史中稀有、高辨识度的标识符（人名、日期、地名、商品名）的精确指纹在 mean pooling 中被稀释，导致召回失败。论文认为瓶颈不是记忆结构，而是检索原语。

**方法关键点**：
- 将每个稀有 token 视为“imprint”，召回过程变成 follow imprint 回到源 session。
- 核心数据结构 Token Profile Table 记录每个 token 的 df、session 集合、consolidation count、co-occurrence 邻域；检索权重为 IDF × session specificity，按 query 中 token 的精确匹配加权求和。
- 无需训练、无需 LLM 辅助建索引、查询时只需 CPU，索引增量构建，不重处理历史会话。
- 可选 dense 补充：用 turn-level dense score max-pool 到 session，与稀疏分数按 α=0.3 混合。
- 在线 consolidation pool：用 IDF 加权 embedding 的 cosine 相似度做近重复合并，四因子权重控制保留 token；生成时将合并后深度排序的单元放在原始对话之前。

**关键实验**：在 LoCoMo（27 sessions）和 LongMemEval（500 sessions）上，IMPRINT 相比最强 baseline（HippoRAG2 / MemGAS）Recall@3 最高提升 +15.75，QA-F1 最高提升 +3.92，且无训练、无 GPU；粒度交叉实验证明 IDF 加权稀疏匹配对 session 级鲁棒，而 dense/BM25 需要 turn 级才能保持性能。

**最值得记住的一句话**：个人记忆召回的关键不是记忆结构，而是检索原语——稀有 token 的精确匹配应作为第一检索信号，而不是被 dense embedding 平均掉。

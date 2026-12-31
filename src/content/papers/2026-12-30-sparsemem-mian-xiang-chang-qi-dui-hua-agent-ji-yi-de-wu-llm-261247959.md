---
title: 'SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory'
title_zh: SparseMem：面向长期对话 Agent 记忆的无 LLM 稀疏检索
authors:
- Zhizhuo Yin
- Yuyang Wang
- Pan Hui
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
arxiv_id: '2612.47959'
url: https://arxiv.org/abs/2612.47959
pdf_url: https://arxiv.org/pdf/2612.47959
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 长期记忆 · 无 LLM 稀疏检索
tags:
- Agent Memory
- Learned Sparse Retrieval
- Sparse Representations
- Conversational Retrieval
- LLM-Free
- Context Engineering
one_liner: 用同一 learned sparse representation 同时构建语义与结构记忆，不调 LLM 即可找回间接证据
practical_value: '- 用 learned sparse 表示做可解释的关联图谱：电商/Agent 场景下，可对商品、query、会话文本生成 sparse
  units，通过共享 distinctive units 建立跨会话/跨类目关联，替代或补充 LLM 抽取实体关系；用 IDF 频带限制 + squared IDF
  权重控制 link 质量。

  - 检索链路借鉴「associative retrieval + local contextual matching」：先从语义 top seeds 沿图传播，再用邻居窗口互补打分，能恢复不含
  query term 的间接证据；适合多跳商品关系、对话式推荐中的前后文证据补充。

  - 工程实现上，sparse 矩阵建图为线性成本，session 级增量更新 <10ms，可支撑千万 token 级历史；适合在推荐系统里做轻量记忆层，替代 LLM
  抽取知识图谱的高成本离线任务。

  - Context organization 经验：先放 top nf 高分结果，再按 session/时间组织，比纯 relevance 排序更利于 reader
  利用证据；在生成式推荐理由、Agent 上下文组装、搜索结果摘要中可复用该布局策略。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**  
长期对话 Agent 记忆可视为预算约束下的检索；但 evidence 往往与问题语义不相似，需要长程话题关联和局部相邻关系等结构信息。LLM 抽取结构质量高但成本极大，dense/keyword 方法又漏召回间接证据。

**方法关键点**  
- 核心表示：用 learned sparse encoder 把每个 turn 编码成带权 semantic units；矩阵 M 既是语义 memory，也是结构来源。  
- 结构记忆：列共享 distinctive units 捕获长程关联，构建 sparse adjacency A；行相邻则提供局部关系。  
- 检索流程：associative retrieval 从 top matches 出发，沿 A 和同 session 邻居传播分数并做 rank fusion；local contextual matching 用邻居窗口重新打分，借互补 unit 恢复间接证据；context organization 在预算内先列 top-turn 再按 session/时间排列。  
- 全程无 LLM，构建线性成本，增量更新快。

**关键实验结果**  
- LoCoMo / BEAM 100K 上，R@30 相对最优 baseline 分别高 8.6% / 10.2%，答案质量高 5.0% / 5.5%；LoCoMo R@50=0.964，BEAM R@50=0.754。  
- 间接证据 recall Ind.@50：LoCoMo 0.741 vs HippoRAG 0.594；BEAM 100K 0.629 vs HippoRAG 0.505，远超 SGMem/EdgeMem。  
- 构建内存比 LLM 方法快 150–3600 倍；search 约 18–26ms，session 增量更新 <10ms；在 BEAM 10M 仍保持领先，LongMemEval 与 AgentMemRec 相当。  
- 消融显示 contextual matching 对召回贡献最大，structural information 主要提升间接证据，context organization 对 answer quality 有独立提升。

**最值得记住的一句话**  
learned sparse representation 的共享/互补 units 天然编码结构信息，让无 LLM 的对话记忆检索同时获得语义与结构召回，成本低且可扩展。

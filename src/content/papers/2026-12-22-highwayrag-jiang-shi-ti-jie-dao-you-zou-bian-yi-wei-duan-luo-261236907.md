---
title: 'HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond
  Multi-Hop Retrieval'
title_zh: HighwayRAG：将实体介导游走编译为段落图实现毫秒级多跳检索
authors:
- Shuning Tang
- Wei Peng
- Xu Liu
- Tingsong Jiang
- Yang Yang
- Benrong Zhang
- Peng Wu
- Wen Yao
affiliations:
- Intelligent Game and Decision Laboratory, China
arxiv_id: '2612.36907'
url: https://arxiv.org/abs/2612.36907
pdf_url: https://arxiv.org/pdf/2612.36907
published: '2026-12-22'
collected: '2026-12-23'
category: RAG
direction: GraphRAG 多跳检索加速 · PPR 离线编译
tags:
- GraphRAG
- Multi-hop QA
- Personalized PageRank
- Offline Compilation
- Efficient Retrieval
- LLM RAG
one_liner: 把实体介导 PPR 游走离线编译成加权段落图，在线用 DPR 种子做固定一步传播，多跳检索降到毫秒级且覆盖近无损
practical_value: '- 离线编译查询无关的图传播算子：推荐/广告里基于商品或实体图谱的多跳兴趣扩展，通常在线做多轮图传播，成本高；可预先对实体-商品邻接矩阵做截断
  Neumann 展开并稀疏化，把实体层游走聚合成商品-商品边，在线只做一次稀疏矩阵乘，延迟大幅下降。

  - 检索分而治之 + source-count fusion：多路召回（向量、倒排、图传播）不需要复杂分数校准，简单的 source-count voting
  在三个 benchmark 上超过 RRF，线上实现成本低；可以先试 vote + 首现顺序打破平局，避免 calibration 开销。

  - 用 root/hop 覆盖分解指导资源分配：在多跳或推理型召回中，先评估哪些证据已被 dense 召回覆盖（root），哪些依赖中间结果（hop），把昂贵的图扩展只用于补充后者；业务中可先离线做类似
  coverage 分解，决定是否对全量流量上重模型。

  - 轻量图构建足够：实体识别用规则/NER + 名词块，不需要 LLM 抽取；实体按表面形式合并，边权重区分命名实体和名词块，再加嵌入相似边。这种低成本建图方式适合大规模电商语料，避免生成式建图的
  token 成本。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
多跳 QA 需要组合多个段落证据，GraphRAG 用实体连接段落并通过 PPR 扩展证据，但迭代 PPR 在线反复更新段落和实体分数，检索开销大。MuSiQue 初探发现：DPR/BM25 对 root passages 的覆盖已达 91.7%，但对 hop passages 仅 50.7%；图传播的主要增益集中在依赖中间答案的 hop 证据。因此，用稠密检索做低成本播种，再用图传播补充 hop 证据，是更合理的分工。

**方法关键点**
- 离线建 passage-entity 图：轻量 NER + 名词块抽取实体，同一表面形式合并；边包括 passage-entity、实体共现、嵌入相似边。
- 精确消除实体分数：通过 block elimination，将 PPR 中实体变量代入段落方程，得到 passage-level 有效算子 αW_α = α M_PE (I - αM_EE)^-1 M_EP。该算子查询无关，可以预计算。
- 用截断 Neumann 展开到 K 阶并稀疏化，得到加权 passage highway。每个 entry 聚合从某段落出发、在实体层走 k 步再返回另一段落的游走贡献。
- 在线：DPR 前 3 个段落作为 seed vector b（按 query-passage 余弦相似度归一化），在编译图上固定 T=1 步传播 r = b + M_PP b，只维护段落分数，不更新实体分数。
- 候选融合采用 source-count voting：DPR、PHP、BM25 及可选 ECP/EGP 五路各投一票，按票数排序，无需分数校准；DG 配置还增加实体层两条路径。

**关键结果**
三个多跳 QA benchmark（MuSiQue、HotpotQA、2Wiki）上，HighwayRAG (DG) 平均 Recall@20 达 91.14%，超过 LinearRAG 的 86.78% 和 PropRAG 的 86.51%。检索时间 DG 为 4.9 ms/query，PG 为 1.9 ms，而 LinearRAG 为 289 ms；在三个数据集合并语料上，PG 约 3 ms/query，比 LinearRAG 快 550 倍以上。控制实验显示，编译传播模块 0.378 ms/query，对比原图 PPR 的 5.020 ms，13.3 倍加速；Recall@20 仅下降 0.18 pp，Hop@20 下降 0.27 pp。端到端答案 F1 平均 61.83，为所有对比方法中最高。

**最值得记住的一句话**：把查询无关的 PPR 传播算子离线编译成段落-段落稀疏权重，在线只用固定一步传播，就能保留 hop 证据覆盖，同时把多跳检索从数百毫秒压到毫秒级。

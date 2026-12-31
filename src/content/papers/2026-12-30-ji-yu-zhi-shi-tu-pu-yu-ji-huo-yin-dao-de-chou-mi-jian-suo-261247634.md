---
title: Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers
title_zh: 基于知识图谱与激活引导的稠密检索查询扩展
authors:
- Seungwon Ha
- Mujeen Sung
- Donghee Choi
affiliations:
- Pusan National University
- Kyung Hee University
arxiv_id: '2612.47634'
url: https://arxiv.org/abs/2612.47634
pdf_url: https://arxiv.org/pdf/2612.47634
published: '2026-12-30'
collected: '2026-12-31'
category: QueryRec
direction: 查询扩展 · 激活引导
tags:
- Query Expansion
- Knowledge Graph
- Activation Steering
- Dense Retrieval
- Query Drift
- LLM Scoring
one_liner: 用 LLM 评分知识单元并加权为 steering vector 注入稠密检索器，减少 query drift
practical_value: '- 电商搜索的 dense retriever 做 query 改写/扩展时，避免直接拼接长文本，容易在 embedding 中稀释原始
  query；若使用开源 encoder/decoder（如 BGE、Qwen3-Embedding），可尝试在 hidden state 加 steering
  vector，保留原 query 文本并复用线上 doc index。需注意闭源 API embedding 模型无法读写隐藏态。

  - 多路候选扩展词/属性/类目三元组先让 LLM 打分，采用分段权重映射（1/2→0，3→0.1，4→0.5，5→1）；无高分候选就不注入，直接回退原 query，可显著降低
  query drift 风险，类似 robust QE 的“宁可不扩”。

  - 构造 steering vector 时用 contrast pair：目标扩展句+query 减去 5 个不相关扩展句+query 的平均隐藏态，并用长度匹配与不相关实体负例，消除输入形式影响；每个
  unit vector 先 L2 归一化再按权重求和，避免向量 norm 主导贡献。这个 trick 可直接迁移到改写向量融合。

  - 召回阶段可借鉴「top-k 三元组 + 尾实体一跳扩展」补足 query 未显式出现的相关实体，提高长尾/多跳搜索；但 latency 约 10.9s/query，适合离线候选生成、难例挖掘或评测优化。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：Query expansion 常把扩展文本拼接到 query 上，dense retriever 会编码成一个 embedding，导致原始意图被稀释，出现 query drift；很多 LLM QE 方法 gains 不稳定。KG 能提供事实，但现有 KG QE 要么把三元组浓缩成一段摘要拼接，要么 embedding 插值，都难以区分有用和误导性知识，且同样存在 drift。需要在“如何加入”上做文章。

**方法关键点**：KG-Steer 把 KG 知识在 retriever 内部通过 activation steering 注入，而非改输入。Stage 1 为每个 query 检索 25 个最相似三元组，沿尾实体做一跳扩展；将相连三元组聚合成不超过 3 个三元组的 knowledge unit。LLM 先写出 reasoning path，再对每个 unit 生成句子、理由和 1-5 分，使用概率加权期望分数映射为权重（1/2→0，3→0.1，4→0.5，5→1）。Stage 2 对每个 unit 构造一个 steering vector：v_u = h_L(unit句+q) - 5 个不相关 unit句+q 的平均隐藏态；所有 unit vector L2 归一化后按归一化权重求和，得到 v，再以强度 α 加到 query 第 L 层隐藏态，后续层继续编码；doc index 不变。没有 ≥3 的 unit 就不 steer。

**关键结果**：在 MultiHop-RAG、2Wiki、MuSiQue、PopQA 四个 benchmark、BGE-large 与 Qwen3-Embedding 0.6B/4B/8B 四个 retriever 上，KG-Steer 在 16 个 setting 中 12 个取得最佳检索分数，12 个取得最佳 robustness index。Ablation 显示去掉 unit scoring 后 MuSiQue BGE Recall@5 从 0.6655 跌到 0.5568；同样的知识用 text concat 只有 0.6152，interpolation 0.6561。多跳问题上，3-hop MuSiQue 只有 KG-Steer 四个 retriever 都显著提升。

**最值得记住的一句话**：QE 中“怎么加知识”和“加什么知识”同样重要；逐条打分并按权重做 activation steering，能比拼接文本更稳定地获得 KG 知识的增益。

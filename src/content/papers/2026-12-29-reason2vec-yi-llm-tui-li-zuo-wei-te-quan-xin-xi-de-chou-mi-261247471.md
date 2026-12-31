---
title: 'Reason2Vec: Dense Retrievers Can Teach Themselves with LLM Reasoning'
title_zh: Reason2Vec：以 LLM 推理作为特权信息的稠密检索自蒸馏
authors:
- Abdelrahman Abdallah
- Mohammed Ali
- Amit Agarwal
- Hitesh Laxmichand Patel
- Muhammad Abdul-Mageed
- Adam Jatowt
affiliations:
- University of Innsbruck
- Oracle AI
- University of British Columbia
arxiv_id: '2612.47471'
url: https://arxiv.org/abs/2612.47471
pdf_url: https://arxiv.org/pdf/2612.47471
published: '2026-12-29'
collected: '2026-12-31'
category: RAG
direction: 推理密集型检索 · 特权信息自蒸馏
tags:
- Dense Retrieval
- Self-Distillation
- Privileged Information
- Late Interaction
- LLM Reasoning
- BRIGHT
one_liner: 训练时把 LLM 生成的推理文本当特权信息蒸馏进单向量，在线无需 LLM 即可匹配测试时推理效果
practical_value: '- 如果训练数据里已有 LLM 生成的推理、用户行为序列或商品长描述，可以用「特权信息 + 自蒸馏」：教师读完整上下文，学生只读原始
  query 单向量，在线不加任何 token 或延迟；电商搜索可以为离线 query/商品对生成购买动机或属性推理，再蒸馏进 query embedding。

  - 教师读长文本用 late interaction（token 对齐相似度）比单向量更好；对商品标题、类目属性、搜索 session 等多概念长文本，可考虑
  ColBERT 式 token-level 蒸馏，而不是直接把上下文压成单向量。

  - 自蒸馏目标用 z(d)=sg[s(q,d)]+t(r,d)，把学生当前分数与教师分数混合，能够稳定训练并在学生已有排序基础上渐进式学习；在弱监督或噪声点击标签上可以借鉴。

  - 用 LLM 对训练 positives 重新打分并按期望分采样，能显著降低弱正样本比例；电商搜索中的点击/转化标签噪声类似，可离线 re-grade 后提升训练质量。

  - 作为 Agent 的检索工具时，简单将原始 query 与 agent searches 的相似度分数相加（各占一半）即可稳定提升效果，不需要调额外参数，适合快速接入
  agentic search。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
推理密集型检索中 query 与相关文档字面重叠低，BRIGHT 上最强方法要么每 query 调用 LLM 生成推理，要么让 LLM Agent 搜索，在线成本高。本文研究能否只在训练时利用 LLM 推理文本，把推理能力压进 dense retriever，使在线只需要原始 query 单向量。

**方法关键点**
- 把 LLM 为每个 query 写的推理文本当作特权信息：训练时教师用 late interaction（token-to-token 最大相似度）读推理文本与候选文档，学生只对原始 query 得单向量。
- 教师分数 z(d)=sg[s(q,d)]+t(r,d)，教师分布 pT ∝ exp(z/2τ)，学生通过 KL(pT||pS) 蒸馏教师排序；教师无梯度，且把学生当前分数混入目标，训练更稳定。
- 保留 ReasonEmbed 的 reasoning-intensity weighted contrastive loss，同时加入 LLM 重打分的 graded positives：用 Qwen3.8-27B 对 positives 打 1–5 分，按期望分采样，降低弱正样本比例。
- 新增真实问题训练数据：StackExchange 引用 Wikipedia 的问答、LeetCode similar problems、NuminaMath 同解题目，并严格去重和排除 BRIGHT 泄漏。
- 最终目标包含三项：LRI + self-distillation KL + 大 retriever 蒸馏 KL。

**关键实验**
- BRIGHT：Reason2Vec-4B 44.5 nDCG@10，超过最强不调用 LLM 的已发布 retriever 6.2 点，超过测试时生成推理模型 MRE-T1 4.9 点。
- TEMPO 34.7，BRIGHT-Pro 72.8，均领先；R2MED 与 ReasonEmbed-Qwen3-8B 相当。
- Ablation：自蒸馏贡献最大 +3.20；query teacher 对 coding 有帮助，reasoning teacher +1.63 且提升全部 7 个 StackExchange 域；最终 recipe 若把 teacher 改回 query，BRIGHT 降至 43.37。
- 诊断：query-teacher variant 读 GPT-4 推理后达 44.59，与 Reason2Vec-4B 用原始 query 的 44.47 无显著差异，说明训练时学到的推理等价于测试时读取 GPT-4 推理。
- Agent 设置：以 Reason2Vec-4B 为搜索工具，同开源 LLM 下比 NVIDIA agentic pipeline 高 5.0 点。

**值得记住**：把 LLM 推理文本当训练期特权信息，用 token-level late interaction 教师蒸馏到单向量 query，可以在不增加在线推理成本的情况下显著提升推理密集型检索。

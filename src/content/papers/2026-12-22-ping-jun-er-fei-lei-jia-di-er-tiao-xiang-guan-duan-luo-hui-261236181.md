---
title: 'Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader''s
  Odds'
title_zh: 平均而非累加：第二条相关段落会降低 LLM 阅读器的答案胜算
authors:
- Zongye Lyu
affiliations:
- Department of Data Science and AI, Monash University
arxiv_id: '2612.36181'
url: https://arxiv.org/abs/2612.36181
pdf_url: https://arxiv.org/pdf/2612.36181
published: '2026-12-22'
collected: '2026-12-23'
category: RAG
direction: LLM 阅读器如何组合多段落证据
tags:
- RAG
- LLM Reader
- Evidence Integration
- Retrieval Evaluation
- Log-odds
- Averaging vs Adding
one_liner: 证明 LLM 阅读器对多个检索段落的证据做加权平均而非累加，弱相关段落可能稀释强证据，且段落价值依赖上下文列表
practical_value: '- 在 RAG 链路中，不要只以 recall/nDCG 判断检索列表对 LLM reader 的价值；当 top 里已有一段强证据时，补充弱相关段落可能降低答案
  log-odds，需考虑去重或降权弱证据。

  - 固定 k 下，用 hit rate 或 precision 等简单标签指标已能较好排序检索系统，无需复杂 reader-aware metric；但在动态选择
  k 或长列表（如 >20）时，要监测模型（尤其小模型）准确率是否随 k 下降，采用能随列表下降的 metric 或早停策略。

  - 多路召回或多种证据源拼给 LLM 时，可借鉴“加权平均”视角：强证据与弱证据并置平均会拉低整体置信度，优先保证最强证据不被稀释；类似地，推荐系统的多路融合若直接交给
  LLM 排序，需要控制弱相关结果混入。

  - 论文给出一个可复用的实验范式：控制长度、控制对、读 log-odds 而非只看最终答案，适合评测自己的 LLM reader 或 reranker 在多文档下的证据组合行为。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**  
RAG 检索通常以 recall、nDCG 等指标调优，这些指标假设相关段落只会增加不会降低列表分数。但读者（LLM）可能并非如此组合证据。论文检验 LLM 阅读器如何组合多个检索段落的证据：是累加还是平均？

**方法关键点**  
- 在 NQ 与 TriviaQA 上，对每个模型无法闭卷回答的问题，选出两个支持段落（单独都引导正确答案，一个强一个弱）。  
- 构造长度匹配的 pair：强段落+弱段落 vs 强段落+filler；以 log-odds 变化为指标，并用控制对消除“任意第二段落的成本”。  
- 拟合五种规则（adding、averaging、max、Kawada & Kellis、Luce），比较预测误差。  
- 进一步在 list of ten 和 20 到 100 段落上检验。

**关键结果**  
- 十个开放权重模型（1.5B–72B，Qwen、Llama、Mistral、Phi）全部显示：弱支持段落单独提高 log-odds 至少 2.5，但在强段落旁降低 0.7–1.8 logits；扣除控制对后的 DiD 合并估计 -2.01（95% CI -2.37 至 -1.65），全部显著为负。  
- 弱段落越弱降得越多，排除 max；加权平均规则在所有模型上预测误差最低；若给 adding 每个类型加 share，shares 总和接近 1（0.91–1.00），而非累加的 2。  
- 在 list of ten 中，同一弱段落在 8 条无关段落中提高 log-odds，说明段落贡献依赖列表上下文。  
- 固定 k 评估检索系统时，hit rate 从 k=3 起排序最好，相关标签已足够；选择 k 时，对 Qwen2.5-3B，准确率在 20 后下降，平均 metric 能提前停止，比 hit rate 多获得 2.41 点。

**最值得记住的一句话**  
LLM 阅读器对多段落的证据是加权平均而非累加，弱相关段落可能稀释强证据，所以“多一条相关文档”未必更好，检索评估需要考虑列表上下文。

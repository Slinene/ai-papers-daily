---
title: 'Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution'
title_zh: 看不是用：基于 OV 回路归因的训练无关 LLM 重排
authors:
- Yixuan Tang
- Yi Yang
affiliations:
- The Hong Kong University of Science and Technology
arxiv_id: '2612.34997'
url: https://arxiv.org/abs/2612.34997
pdf_url: https://arxiv.org/pdf/2612.34997
published: '2026-12-20'
collected: '2026-12-23'
category: RAG
direction: 训练无关 LLM 重排 · OV 回路归因
tags:
- LLM reranking
- OV circuit
- training-free
- attention attribution
- agentic search
one_liner: 用注意力头的 OV 输出对答案方向的真实贡献来重排，替代只看 QK 注意力
practical_value: '- 在搜索/广告相关性或 RAG 重排里，如果使用 white-box LLM，不要直接拿 query 到 item/passage
  的 attention 作为相关分；改用冻结 LLM 生成一句简短答案，对比有/无 context 的 hidden state 得到「证据方向」，累计每个候选的
  weighted OV 正向投影。这能缓解词面重叠高但非真正相关的问题。

  - Head selection trick：用一个小标注 query 集预选 top-K heads（如 16/1152），测试只在这些 heads 上求和；既降低计算，又比全
  head ICR 和 QK 选 head 更稳。工程上可离线选一次、跨域复用。

  - 对 dense 召回候选尤其有价值：OVHead 在 dense candidates 上显著超过监督重排器，尤其在推理型、低词面重叠场景。可作为 zero-shot/冷启动
  reranker，或与监督模型融合。

  - 多轮 Agent 搜索或对话式购物中，早期 rerank 误差会传导；OV 信号更偏向提供推理证据的段落，提升后续 sub-query 与最终答案质量。实现上延迟增加极小，因为复用
  passage KV cache，只多一次 query-only forward。'
score: 9
source: huggingface-daily
depth: full_pdf
---

## 动机
段落重排通常依赖监督模型，但监督模型有标注成本且分布漂移风险。训练无关 LLM 重排器常用 query-key (QK) attention 给候选段落打分，假设被 attention 多的候选更相关。然而 QK attention 只表示模型「看向哪里」，容易被 query 词面重叠误导；高注意力不一定代表模型真的用该段落生成答案。本文主张应度量「用了什么」而非「看向哪里」。

## 方法关键点
- 冻结 LLM 先为 query 生成一句简短答案；取相同 answer token 在有/无候选段落两种输入下的 final hidden state，归一化差作为 answer direction。
- 对每个 attention head 与每个 token，计算 weighted OV 向量 z_{t,n}=a_{t,n}W_O v_n 在该方向上的投影，只保留正值，求和到段落，再平均到解码步。
- 用 [D; "N/A"] 做 null calibration 去掉 query 无关 attention；对每个 head 在候选间做 z-score 标准化。
- 用小规模标注校准集选 top-K heads：softmax 概率落在相关段落上的质量指标；测试时只在选中 heads 上求和。

## 关键实验
- BEIR 11 个数据集、BM25 top-100 上，三种 LLM 均超越训练无关 baseline：Qwen3-4B-Instruct 平均 NDCG@10 为 53.44，高于 QRHead 的 52.52；SmolLM3-3B 为 49.33 vs 45.11。
- BRIGHT-Pro 低词面重叠推理检索上优势扩大：Qwen3-4B-Instruct 47.74 vs QRHead 45.63；Llama-3.1-8B 47.46 vs 44.21。
- 多轮 agentic search 中 OVHead 超过 QRHead 和监督 Jina-Reranker-v3.5，且在 dense candidates 上优势更明显。
- 分析与消融：OVHead 选出的 heads 仅约一半与 QK 重叠、层更深；禁用 OV heads 比禁用 QRHead heads 对答案生成破坏更大。Positive filtering 最关键，去掉后 Qwen3-4B 下降 3.42 NDCG。

## 最值得记住的一句话
QK attention 是「看」，OV 投影才是「用」；训练无关重排应从模型生成答案的 hidden state 出发，度量候选内容对 answer direction 的正向贡献。

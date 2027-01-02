---
title: Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced
  Hesitation
title_zh: 推理型RAG中仅用预填充的推理成本攻击与防御：冲突诱发犹豫
authors:
- Chengliang Liu
- Liang-Bo Ning
- Wenqi Fan
- Qing Li
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2612.50090'
url: https://arxiv.org/abs/2612.50090
pdf_url: https://arxiv.org/pdf/2612.50090
published: '2026-12-31'
collected: '2027-01-02'
category: RAG
direction: RAG 推理成本攻击与防御
tags:
- RAG
- Reasoning LLM
- Inference-Cost Attack
- Prefill Activations
- RL-based Poisoning
- Defense
one_liner: 提取冲突诱发犹豫激活方向，实现仅预填充的RAG推理成本攻击与防御，奖励评分加速106.6倍
practical_value: '- 在电商搜索/推荐 Agent 的 RAG 链路中，检索返回的第三方内容可能被恶意注入，诱导模型产生超长思维链，直接推高线上推理成本。可借鉴
  CIH-Shield 思路：用白盒代理模型提取 2 个近正交的“冲突诱发犹豫”激活方向，在 prefill 阶段对每个候选 context 做一次投影打分，95ms
  级筛查可疑段落，拦截成本型毒化，适合在线低延迟场景。

  - 该方向具有跨模型迁移性：在 5 个未参与训练的 frontier 目标模型上，prefill 投影与输出长度变化显著相关，无需目标模型梯度或长度监督。工程上可以用开源代理模型预提取方向，作为通用成本风险检测器，避免对线上大模型做频繁解码式评估。

  - 攻击侧 HARP 用 prefill 信号替代完整解码奖励，能 106.6× 加速单次奖励评分、5.69× 加速 RL 优化，且成本放大效果和答案准确率与
  decoded-reward 基线持平。若业务中要做对抗性压测或生成式推荐鲁棒性评估，可复用该加速思路，大幅降低红队训练成本。

  - 防御阈值用 benign-calibrated 方式设定，即基于良性样本校准方向投影的分布，避免对正常内容误杀。在电商推荐理由生成、query 改写、对话式导购等
  RAG 场景，可结合自身日志构建良性校准集，设定轻量 prefill 风险阈值，实现低成本上下文安全过滤。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：RAG 让推理型 LLM 能回答知识密集型查询，但也引入推理成本攻击面——单条被注入的检索段落就可能诱导模型产生超长思维链。现有 stealthy 成本攻击在奖励评估时需要解码完整响应，训练时间与输出长度直接耦合，优化成本极高。

**方法关键点**：作者研究能否在解码开始前，仅从 prefill 激活中读取“推理会变长”的信号。在开源代理模型上，用长度匹配的事实冲突与 deliberative-style 对比样本，提取两个近正交的 Conflict-Induced Hesitation (CIH) 方向。沿这些方向正 steering 能放大 held-out 推理查询的响应长度，且其 prefill 投影与 5 个未见过的 frontier 目标模型在 clean-relative 输出长度变化上相关，无需长度监督。攻击方法 HARP 把该 prefill 信号作为 surrogate reward，替代完整解码奖励。防御方法 CIH-Shield 复用同一组冻结方向，结合 benign-calibrated 阈值，在 95ms 内筛查检索到的 context 并隔离可疑段落。

**关键结果**：HARP 相比 decoded-reward 基线，奖励评分加速 106.6×，完整强化学习加速 5.69×，同时保持相近的成本放大能力和答案准确率。CIH-Shield 在 overt cost 和 answer-poisoning 攻击下减少 23%–46% 的超额输出成本，在 covert RL 攻击下减少 5.6%–10.4%。

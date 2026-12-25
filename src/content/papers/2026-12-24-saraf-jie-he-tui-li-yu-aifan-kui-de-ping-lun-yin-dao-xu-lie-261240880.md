---
title: 'SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback'
title_zh: SARAF：结合推理与AI反馈的评论引导序列增强
authors:
- Zixuan Li
- Yunshan Ma
- Lizi Liao
- Tat-Seng Chua
affiliations:
- National University of Singapore
- Singapore Management University
arxiv_id: '2612.40880'
url: https://arxiv.org/abs/2612.40880
pdf_url: https://arxiv.org/pdf/2612.40880
published: '2026-12-24'
collected: '2026-12-25'
category: RecSys
direction: 短序列推荐的数据增强 · LLM + AI反馈
tags:
- Sequential Recommendation
- Data Augmentation
- LLM
- DPO
- AI Feedback
- Review-guided
one_liner: 用LLM从评论提取特征并生成带推理的反向增强序列，通过AI反馈DPO对齐下游推荐性能
practical_value: '- 短序列/冷启动场景可借鉴：用LLM生成伪历史交互扩充用户序列，提升现有序列模型（如SASRec）效果；三阶段设计（先SFT学反向生成
  → 加入reasoning → 用下游模型排名构造偏好对做DPO）能显式对齐业务指标。

  - 评论数据丰富时，用外部LLM提取用户/物品的aspect特征作为prompt上下文，增强生成交互的个性化与语义一致性，类似思路可用于电商评论区或客服对话。

  - AI反馈代替人工标注：直接复用现有序列推荐模型作为labeler，对候选增强序列打分构造偏好对，成本低；DPO比RLHF简单稳定，适合工程落地。

  - 工程细节可复用：LoRA微调8B模型；生成文本通过fuzzy matching映射回item ID，设置阈值平衡覆盖率和精度；候选增强用采样生成，最终推理用greedy解码；增强数量需按数据调优，存在最优值。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

动机：真实电商中大量用户行为序列很短，例如Yelp超50%序列长度不足5，限制序列推荐模型效果。已有反向增强方法（ASReP、BARec、DiffuASR等）虽能生成伪历史交互，但缺少下游任务信号对齐，且过程不可解释。

方法关键点：
- 三阶段LLM增强框架：1）SFT：在长序列上微调Llama-3.1-8B，学习给定观察序列生成反向历史交互；2）reasoning-aware instruction tuning：用外部LLM生成推理轨迹，让模型先分析用户偏好/物品特征再输出增强序列，提升可解释性；3）AI反馈DPO：对同一输入采样两个候选增强，用SASRec排名目标item构造偏好对，再用DPO优化增强模型，使生成结果对齐下游推荐性能。
- 评论特征注入：用Gemini从用户/物品评论中提取最多3个aspect特征（如“友好员工:正面”）并格式化为JSON，作为prompt上下文，增强个性化与语义一致性。
- 文本到item ID的grounding：生成文本通过fuzzy matching映射回item ID，设置相似度阈值平衡覆盖率和精度。

关键实验：在Amazon Beauty、Toys、Yelp三个数据集上，以SASRec为下游模型，与Random、ASReP、BARec、DiffuASR、RepPad等baseline对比。SARAF在所有数据集所有指标上取得最优，例如Beauty NDCG@10从0.3422提升到0.3537，Yelp NDCG@10从0.6298提升到0.6504。消融表明，仅加reasoning略有下降，但引入DPO后恢复并进一步提升，说明AI反馈对齐是关键。增强数量存在最优值（Beauty/Toys/Yelp分别为4/6/10）。

值得记住的一句话：与其只生成看似合理的伪交互，不如让增强序列接受下游推荐模型的排名反馈，用DPO直接把生成器对齐到业务指标上。

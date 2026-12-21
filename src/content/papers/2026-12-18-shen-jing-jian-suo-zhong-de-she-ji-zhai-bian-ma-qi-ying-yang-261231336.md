---
title: 'Design Debt in Neural Retrieval: Encoders Should Read Like BM25'
title_zh: 神经检索中的设计债：编码器应像BM25一样阅读
authors:
- Pierre Erbacher
- Thibault Formal
- Paulo Roberto Moura Junior
- Cosimo Rulli
- Sebastian Bruch
affiliations:
- Linkup, Paris
arxiv_id: '2612.31336'
url: https://arxiv.org/abs/2612.31336
pdf_url: https://arxiv.org/pdf/2612.31336
published: '2026-12-18'
collected: '2026-12-21'
category: Training
direction: 检索模型训练 · 文本归一化
tags:
- neural retrieval
- text normalization
- BM25
- encoder pretraining
- dense retrieval
- late-interaction
one_liner: 将BM25式文本归一化引入神经检索全流程，让编码器专注粗粒度匹配，提升检索效果与效率
practical_value: '- 在电商搜索/推荐中，对 query、商品标题/描述统一做大小写折叠、词干化、去停用词标点，能让模型聚焦核心词匹配，减少输入长度，降低线上编码延迟和成本；中文场景可先分词再归一化。

  - 训练向量召回/稀疏召回模型时，建议从 tokenizer 开始就做领域特定归一化，并在预训练阶段就用归一化后的文本，而不是仅在 fine-tune 时处理，避免通用模型为语言建模学到的细粒度语言特征浪费容量。

  - 归一化对 dense、late-interaction（如 ColBERT）、sparse（如 SPLADE）三种检索架构都有效，可在商品搜索多路召回中复现这一
  trick，通过 A/B 测试验证离线 nDCG 与线上指标。

  - Racine 系列（17M/150M 参数）在 BEIR-15 上达到 SOTA 或强竞争力，说明小模型配合归一化也能取得好效果，适合资源受限团队优先训练检索专用小编码器，而非盲目上大模型。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**  
神经检索模型通常从通用文本编码器微调而来，继承了为语言建模设计的细粒度语言特征，但检索更依赖 query-document 的粗粒度匹配，形成“设计债”。  

**方法关键点**  
受经典 BM25 文本归一化启发，将 case folding、stemming、stopword/punctuation removal 应用到神经检索全流程：tokenizer 训练、encoder 预训练（17M/68M/150M 三个尺度）、以及 dense/late-interaction/sparse 三种检索架构微调。随后用现代预训练数据和检索训练配方 scale up，发布 Racine-xs（17M）和 Racine（150M）两个编码器。  

**关键结果**  
归一化不仅缩短输入序列带来效率提升，还让编码器在检索任务上更有效。Racine late-interaction retriever 在 BEIR-15 上达到 58.7 nDCG@10，比可比的 ModernBERT-based LateOn 高 1.5 点。结论：编码器“读什么”与“怎么训练”同样重要，检索基础模型不应简单继承通用模型设计。

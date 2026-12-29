---
title: 'MinervaE: Training an Open-Source Multilingual MoE with Two Pivot Languages'
title_zh: MinervaE：训练以英意双枢轴语言的开源多语言 MoE
authors:
- Luca Moroni
- Raffaele Pisano
- Bruno Francesco Nocera
- Luca Gioffré
- Marina Iuliana Aur
- Elena Marafatto
- Alberte Fernández-Castro
- Francesco Ortame
- Roberto Navigli
affiliations:
- Sapienza NLP Group
- Babelscape
arxiv_id: '2612.27322'
url: https://arxiv.org/abs/2612.27322
pdf_url: https://arxiv.org/pdf/2612.27322
published: '2026-12-16'
collected: '2026-12-29'
category: LLM
direction: 多语言 MoE 预训练与开源
tags:
- MoE
- Multilingual
- Open-source
- Pretraining
- Tokenizer
- Italian
one_liner: 开源 20B/3B 多语言 MoE，以英意双枢轴语言预训练 8.3T tokens，意大利语基准领先
practical_value: '- **双枢轴语言训练策略**：电商多语言场景（如欧洲市场）可借鉴其以两种核心语言为 pivot 的预训练设计，平衡通用能力与目标语言表现，避免纯英语中心导致的小语种退化。

  - **三阶段数据质量递进**：在训练基座模型或领域适配时，先大规模低质数据后逐步引入高质量数据，能提升最终效果，适合推荐/搜索系统构建多语言底座。

  - **Bi-pivot tokenizer 优化形态丰富语言**：针对意大利语等形态复杂语言定制 tokenizer 可显著提升 tokenization 效率，对多语言
  query 理解、长尾搜索词处理有直接借鉴意义。

  - **MoE 效率与开放实践**：20B 总参数仅 3B 激活，推理成本低，适合电商场景部署；同时公开训练数据与中间检查点，便于团队复现和二次开发。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有开源 LLM 以英语为中心，缺乏将多种语言置于同等重要地位的训练策略研究，尤其缺少非英语 pivot 语言的大规模开源案例。

**方法关键点**：MinervaE 是一个开源多语言 MoE 语言模型，总参数 20B，每 token 激活 3B。预训练数据约 8.3T tokens，覆盖 24 种欧洲语言，英语和意大利语作为 pivot 语言。模型采用 bi-pivot tokenizer，专门优化意大利语形态和 tokenization 效率；预训练分三阶段，逐步提升数据质量。同时公开训练数据、中间检查点和文档。

**关键结果**：模型在通用性能上表现强劲，在意大利语言和文化基准上取得领先结果。作为开源可复现案例，展示了双枢轴语言策略在大规模多语言训练中的有效性。相比之前的意大利语 LLM（如 Minerva 系列），MinervaE 在参数量、数据规模和透明度上进一步提升。

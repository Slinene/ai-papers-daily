---
title: Implicit Neural Tokenizers
title_zh: 隐式神经分词器：可端到端训练的子词分词替代方案
authors:
- Benjamin Minixhofer
- Clara Meister
- Omer Goldman
- Anna Korhonen
- Edoardo M. Ponti
affiliations:
- University of Cambridge
- EPFL
- Imperial College London
arxiv_id: '2612.26601'
url: https://arxiv.org/abs/2612.26601
pdf_url: https://arxiv.org/pdf/2612.26601
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: LLM 分词器端到端训练与优化
tags:
- tokenizer
- end-to-end training
- reinforcement learning
- LLM
- compression reward
- subword
one_liner: 提出 Implicit Neural Tokenizers，作为现有子词分词器的神经替代，可通过强化学习端到端训练，改善字符理解、长上下文、数学与代码任务
practical_value: '- 在电商搜索/推荐场景中，针对商品标题、查询词、类目描述等特定领域语料，可用 INT 替代固定 BPE/WordPiece 分词器，通过端到端训练降低
  token 数、提升长尾词与字符级理解，直接改善长查询和拼写变体的召回。

  - 借鉴其「语言建模损失 + 压缩奖励」的组合训练目标：在保持下游任务能力的同时优化 token 效率，可用于减少线上推理的 KV cache 和首 token
  延迟，适合对延迟敏感的推荐/广告排序服务。

  - INT 作为 drop-in replacement 不改变 LLM 架构，无需重新设计模型或引入 latent tokenization，工程上可在现有
  Llama/Qwen 等基座模型上低成本适配垂直领域（如商品编码、促销文案），避免人工设计 tokenizer 迁移。

  - 强化学习在离散 token 选择上的应用思路可迁移到 Agent 的工具调用或 query 改写：用可微代理或 REINFORCE 类算法直接以任务奖励（如点击率、转化率）优化离散动作，而不必依赖监督数据。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：固定子词分词器（如 BPE、WordPiece）在特定领域（数学、代码、长上下文）常产生次优切分，导致 token 效率低、字符理解差。端到端训练分词器通常需要专门架构（如 DTP、H-Net 的 latent tokenization），难以直接用于现有 LLM。  
**方法关键点**：提出 Implicit Neural Tokenizers (INT)，作为子词分词器的神经代理，兼容现有子词 LLM 架构，可直接替换原分词器。训练时采用强化学习，以语言建模损失为奖励，端到端优化分词器与 LLM；也可结合压缩奖励，自动完成传统上手动进行的 tokenizer 迁移，在能力-效率 Pareto 前沿上改进。  
**关键结果**：在 Llama-3.2-1B 等模型上，将原有分词器转换为 INT 后，在字符理解、长上下文、数学和代码任务上取得提升，尤其当原分词器对领域次优时。例如在字节/ token 和词汇量不变或更优的情况下，各项任务分数提高（具体数值见论文表1）。INT 保持了子词级 LLM 的架构同质性、可扩展性和效率，同时实现从字节到字节的全神经端到端训练。

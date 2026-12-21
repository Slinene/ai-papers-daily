---
title: 'TRIM: Training-Free Retrieval from Intermediate Model States'
title_zh: TRIM：中间模型状态的无训练检索恢复框架
authors:
- Runpu Wang
- Zongxi Li
- Haoran Xie
affiliations:
- Lingnan University, Hong Kong
arxiv_id: '2612.29933'
url: https://arxiv.org/abs/2612.29933
pdf_url: https://arxiv.org/pdf/2612.29933
published: '2026-12-18'
collected: '2026-12-21'
category: RecSys
direction: LLM embedding 中间层检索与早退优化
tags:
- early exit
- dense retrieval
- intermediate representation
- training-free
- geometric calibration
- token matching
one_liner: 中间层检索差源于聚合与几何瓶颈，无训练恢复管道保留 91.6% nDCG@10 且省 27-31% 编码时间
practical_value: '- 线上向量召回/检索可在不重训 embedding 模型的前提下，用 Attention² Readout 复用模型自身注意力权重做中间层
  token states 加权池化，替代单一 last-token/CLS 读法，显著提升早退质量（如 Qwen L22 从 2.2% 提升到 80.3% 联合校准）。

  - 使用 unlabeled anchors 离线拟合 closed-form ridge 映射（geometric calibration）将早退向量对齐到
  full-depth 嵌入空间，可继续复用已有 full-depth 文档索引，无需重建索引，节省大量工程成本。

  - 诊断中间层是否有检索证据时，先用 MaxSim token 级匹配（类似 ColBERT late interaction）快速判断信息是否已存在，避免错误归因为层缺失信息而做无效微调。

  - 早退层选择不是固定的，需按模型和任务在验证集上离线选择最佳 readout（native vs Attention²）和层数，同时关注校准 scale 对排序的影响（Proposition
  2），不要只凭重构误差判断。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
LLM 作为 dense retriever 时全深度编码开销大，但中间层用 native pooling（last token 或 CLS）读出常常检索性能极差（如 Qwen3-Embedding-4B 在 L22 只保留 2.2% nDCG@10），这引发核心问题：中间层是缺少检索信息，还是信息存在但以单向量读法不可访问？该问题对 early exit 和表征理解十分关键。

## 方法关键点
- 无训练诊断框架 TRIM，包含三个工具：MaxSim token 匹配、Attention² Readout、几何校准。
- **MaxSim**：直接对中间层 token states 做 token 级 late interaction（类似 ColBERT），绕过单向量池化，判断信息是否已存在。
- **Attention² Readout**：复用模型自身的注意力权重，对 pooling 位置（如 last token）对应的注意力行重新聚合该层的输出 token states，得到单向量，无新增参数。
- **Geometric calibration**：用 unlabeled anchors 拟合 closed-form ridge 映射（式 3、4），将早退向量对齐到 full-depth 嵌入空间，可保持既有 full-depth 文档索引不变。
- **理论分析**：Proposition 2 解释校准 scale 改变排序的机制；Theorem 1 给出固定文档索引下保持排序的精确误差阈值；Theorem 2 证明小重构误差也能导致 nDCG 大幅下降。

## 关键实验
- 在 BEIR 的 SciFact、NFCorpus、FiQA 三个数据集上，Qwen3-Embedding-4B、E5-Mistral-7B、Qwen3-Embedding-0.6B 等模型：浅层（L8）MaxSim 保留 74.0% nDCG@10，native pooling 仅 1.8%，说明信息已存在但分散在 token 中。
- Qwen L22 四个组合：native 2.2%、Attention² only 11.2%、calibration only 32.8%、both 80.3%，联合增益大于单独增益之和，表明聚合与几何瓶颈互补。
- 在七数据集、Qwen L25 的 Attention² + calibration 早退查询，保留 91.6% nDCG@10，Recall@100 超 94%，同时减少 query 编码时间 26.8-30.5%（A800，batch=1）；端到端检索（含索引搜索）在 SciFact/NFCorpus 上减少 24-26% 批次时间。
- 校准并不依赖重建误差：在全部 12 个测试设置中，分析尺度校准虽增加 cosine 重构误差但改善检索点估计。

最值得记住的一句话：中间层检索性能差通常不是信息缺失，而是单向量读法未能聚合分散在 token 中的证据，以及嵌入空间几何与 full-depth 索引不匹配；通过训练无关的注意力重读和几何校准，可以在几乎不损失质量的前提下大幅降低编码成本。

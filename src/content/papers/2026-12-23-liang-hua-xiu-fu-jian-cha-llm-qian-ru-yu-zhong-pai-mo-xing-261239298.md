---
title: 'Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below
  16 Bits'
title_zh: 量化、修复、检查：LLM 嵌入与重排模型低比特极限
authors:
- Lorenz Wendlinger
- Wissal Messikh
- Michael Dinzinger
- Florian Wahl
affiliations:
- TH Deggendorf
- Universität Passau
arxiv_id: '2612.39298'
url: https://arxiv.org/abs/2612.39298
pdf_url: https://arxiv.org/pdf/2612.39298
published: '2026-12-23'
collected: '2026-12-24'
category: RecSys
direction: LLM 检索排序模型量化与无标签评估
tags:
- quantization
- LLM rerankers
- embedders
- label-free evaluation
- imatrix
- nDCG
one_liner: 对 16 个 LLM 嵌入/重排模型量化，发现 Q4_K_M 已损 Qwen3，imatrix+低秩适配可修复至 Q3_K_M，top-10
  重叠可无标签预测失效
practical_value: '- 线上检索 pipeline 里不要直接照搬生成模型的量化结论：LLM reranker/embedder 对 nDCG 的小幅掉点更敏感，Q4_K_M
  在浅层 benchmark 上可能看不出，但在深度标注的 TREC DL 上 Qwen3 reranker 已经损失 0.013 nDCG@10，建议用深度标注集做量化等级验收。

  - 想要更激进的 3-bit 量化，可以用 llama.cpp 的 imatrix（从 MS MARCO 文本计算）作为免费修复，能消除 Q3_K_M 最高九成损失；如果还不够，叠加一个小型低秩
  adapter（LoRA 思路）即可，12/16 模型能稳定在 Q3_K_M，中位模型文件比 16-bit 小 66%。

  - 无标签在线监控可直接复用：量化模型与自身 16-bit 版本的 top-10 重叠度能预测该量化等级是否失效（AUC 0.93，跨模型/格式/引擎/修复 AUC
  0.96），无需 relevance judgments；但阈值需要按 query 数量和 list depth 重新校准，适合做上线前的自动化回归检查。

  - 省下的显存可以反哺 generator 或换更大的 ranker，尤其适合电商搜索里生成器与 reranker 共卡部署的场景，但要以检索精度为约束做整链路权衡。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：检索 pipeline 中 LLM reranker 和 embedder 常与生成模型一起量化，但生成任务的 4-bit 量化结论不一定适用于排序——排序依赖候选之间的微小分数差，且浅层 benchmark 可能掩盖掉点。

**方法关键点**：在深度标注的 TREC DL pools 上，对 16 个 LLM 嵌入/重排模型系统评估低于 16-bit 的量化等级，考察在 nDCG@10 波动 ±0.01 内能压到多低；测试 llama.cpp 的 importance matrix（imatrix，从 MS MARCO 计算）作为免费修复，以及低秩 adapter 作为进一步修复；提出无需 relevance judgments 的失效预测方法：量化模型与自身 16-bit 版本的 top-10 重叠度。

**关键结果**：安全量化等级因模型而异，从 Q8_0 到 Q3_K_M，中位模型文件比 16-bit 小 61%；常见 Q4_K_M 已让两个 Qwen3 reranker 掉 0.013 nDCG@10；imatrix 能消除 Q3_K_M 最高九成损失，叠加低秩 adapter 后 12/16 模型稳定在 Q3_K_M，中位节省 66%；top-10 重叠度预测失效的 AUC 为 0.93，跨未见模型/格式/引擎/修复时 AUC 0.96、准确率 89%，但阈值需匹配 query 数量和 list depth。

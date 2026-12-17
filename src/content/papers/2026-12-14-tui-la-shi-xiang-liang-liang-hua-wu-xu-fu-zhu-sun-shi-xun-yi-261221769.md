---
title: 'Pull-Push Vector Quantization: Learning Every Code without Auxiliary Losses'
title_zh: 推拉式向量量化：无需辅助损失训练每一个码本向量
authors:
- Joowon Kim
- Jung Hyun Lee
- Joonsuk Park
- Eunho Yang
- Jeonghoon Kim
affiliations:
- NAVER Cloud
- KAIST
- University of Richmond
- AITRICS
arxiv_id: '2612.21769'
url: https://arxiv.org/abs/2612.21769
pdf_url: https://arxiv.org/pdf/2612.21769
published: '2026-12-14'
collected: '2026-12-17'
category: Training
direction: 多模态 AR 生成中的 VQ 训练
tags:
- Vector Quantization
- Autoregressive Generation
- Codebook Learning
- Image Tokenizer
- Training Method
one_liner: 用重建损失梯度通过高斯核直接更新所有 code，替代 VQ 训练中的辅助损失
practical_value: '- 生成式推荐若使用 Semantic ID 或 VQ 对 item/创意/query 离散化，可借鉴 PPVQ：仅用最终生成/重建损失训练
  codebook，去掉 commitment loss，避免辅助损失与主任务梯度冲突，实验显示能提升 code 利用率与下游生成质量。

  - 当 ID 编码器与序列模型联合训练时，可用高斯核加权回传生成损失到所有 code，使离散表示空间更贴合业务目标，减少手动调辅助损失权重；推荐场景可将现有 VQ
  辅助损失替换为 PPVQ 的 pull-push 机制。

  - 该机制可泛化到 embedding 量化、向量检索索引（如 PQ/OPQ）训练：只优化业务指标（点击率/召回率/重构误差），不再同时拉 code 和 encoder，可能改善检索索引质量。

  - 工程实现上，PPVQ 只需计算距离和重建梯度，无额外复杂超参，可较容易集成到现有 VQ 模块中。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**  
AR 图像生成依赖 VQ tokenizer 将图像转为离散 token，但最近邻分配无法将梯度传回 codebook，因此传统训练需要 codebook loss 和 commitment loss 两个辅助损失。这些损失在 encoder 特征空间最小化距离，与最终重建损失并不一致。作者发现 codebook loss 梯度与重建梯度对齐较差，commitment loss 梯度对多数 encoder 特征甚至与重建梯度相反。

**方法关键点**  
提出 Pull-Push Vector Quantization (PPVQ)。对每个 encoder feature，基于其与所有 code 的距离计算高斯核权重，将重建损失梯度加权传递给每个 code：若某 code 被选中会降低损失，则梯度将该 code 拉向 feature；否则推开。这个 pull-push 梯度完全取代辅助损失，使整个 tokenizer 仅用重建损失训练，同时保持所有 code 被使用。

**关键结果**  
在 ImageNet 256×256 上，仅将 FVQ 和 IBQ 的 quantizer 替换为 PPVQ，在所有测试的 codebook size 下均降低 rFID；用 PPVQ tokens 训练的 class-conditional AR 模型达到更低 gFID。与 GEAR 联合训练时，PPVQ 相比 IBQ 将 gFID 降低 18–30%。

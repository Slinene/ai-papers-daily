---
title: 'RecFormer: Unified Feature Interaction and Sequence Modeling from Co-Scaling
  to Industrial Serving'
title_zh: 统一特征交互与序列建模：从协同缩放到工业部署
authors:
- Tingyu Jiang
- Yuan Le
- Jianyang Zhai
- Yang Feng
- Xiongwen Yang
- Chunwen Pan
- Xin Xiong
- Bin Hu
- Kai Fu
- Yunxing Xin
affiliations:
- Tencent Inc., Shenzhen, China
arxiv_id: '2612.26106'
url: https://arxiv.org/abs/2612.26106
pdf_url: https://arxiv.org/pdf/2612.26106
published: '2026-12-16'
collected: '2026-12-17'
category: RecSys
direction: 统一推荐架构 · 稠密与序列联合缩放
tags:
- RecFormer
- Unified Modeling
- Feature Interaction
- Long-sequence Modeling
- Knowledge Distillation
- Serving Optimization
one_liner: 提出RecFormer统一编解码架构，通过域感知序列编码与目标感知记忆压缩，实现稠密参数与长序列联合扩展并上线广告pCVR
practical_value: '- **用户侧/候选侧计算解耦**：将用户行为序列编码设计为候选无关（DASE），可在检索阶段或异步离线预计算KV cache和hidden
  states，跨候选、跨请求复用；电商推荐中可把长序列Self-Attention编码提前完成，在线仅做轻量candidate readout，显著降低排名延迟。

  - **用压缩记忆Token做目标感知交互**：把长序列按段聚合成较短的Seq Memory Tokens，仅让这些token与候选/用户特征交叉，避免写回原始序列造成噪声和候选依赖；按时间分段且近端更细粒度，适合电商多域行为序列建模。

  - **多通道蒸馏上线**：大模型离线训练后，同时蒸馏logits和hidden states到线上小模型；hidden cache一次生成，可量化FP8以降低存储；学生可超过teacher且线上无额外成本，是广告/推荐模型升级的可复用打法。

  - **异构字段的读出设计**：SeqDecoder采用per-token QGO的HCA代替统一cross-attn或token-as-head，扩大字段读出子空间；TokenMixing参数-free操作比Self-Attention更适合异构非序列token交互，可作为特征交互模块选型参考。'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
工业广告排序模型需要同时扩展密集参数容量与行为序列长度，但现有统一backbone在异构字段、多域历史上要么统一注意力导致噪声和低效，要么将候选信息写回原始长序列使状态无法跨候选复用，难以平衡双向信息流与在线成本。

**方法关键点**
- Encoder–Decoder架构：DASE对每个行为域独立编码（主域full attention、辅助域滑窗sparse attention），不依赖候选；
- TASE利用候选信息更新压缩的Seq Memory Tokens（分段聚合，近期细粒度），承载跨域交互；
- SeqDecoder用HCA以per-token QGO读取原始序列与memory，再做TokenMixing和PerToken-SMoE特征交互；
- 训练/推理协同优化：ragged operators、structured masked FlashAttention、agentic kernel fusion、用户共享预计算、indexed value broadcast、混合精度。

**关键实验**
在TaobaoAd和TAAC-2025两个公开数据集上取得最高test AUC；工业20B样本广告数据集上，RecFormer 1.23B达到ΔAUC +0.56pp，超过MixFormer +0.22pp；DASE移除损失0.22pp但per-request FLOPs几乎不变，证明用户侧计算摊销有效；多通道蒸馏将11.5B teacher迁移至1B student获得+0.31pp，超过logit蒸馏+0.14pp；线上微信视频号广告pCVR全量，RecFormer-1.1B相对MixFormer-1.1B GMV+2.16%，升级到3.5B/1.9B再+3.12%。

**最值得记住的一句话**
把候选无关的用户序列编码与候选相关的轻量记忆交互拆开，既能复用计算又能保持双向信息流，是工业级统一推荐架构落地的关键。

---
title: Learning When to Forget at Long Contexts
title_zh: 学习何时遗忘：长上下文查询相关位置衰减
authors:
- Jatin Prakash
- Aviv Bick
- Luke McDermott
- Rajesh Ranganath
- Albert Gu
- Nimit Sohoni
arxiv_id: '2612.49109'
url: https://arxiv.org/abs/2612.49109
pdf_url: https://arxiv.org/pdf/2612.49109
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 长上下文位置编码 · Query-Dependent Decay
tags:
- position encoding
- long context
- ALiBi
- NoPE
- query-dependent decay
- FlashAttention
one_liner: 提出 QDecay，让每个 query 在读时缩放 ALiBi 衰减甚至关闭恢复 NoPE，实现 16 倍外推与远距离召回大幅提升
practical_value: '- 长用户行为序列建模：在 attention 位置偏置上引入 query-dependent decay，让当前候选/query
  token 自己决定是否关闭远距离衰减去召回几个月前的点击行为。相比固定 RoPE 或手工 sliding window + NoPE 混合，只需每层加一个线性层和每头一个标量，参数<0.1%，且
  tile-wise 实现兼容 FlashAttention，适合线上长序列。

  - Agent 长对话上下文检索：可迁移 read-time 衰减思路，让模型在回答/工具调用时把 decay 调到零（恢复 NoPE）去取回早期指令或工具结果，而在局部推理时保留
  recency。关键实现 trick 是 ReLU 而不是 softplus，确保能精确关闭衰减；设置衰减 floor 会显著损害长程召回。

  - 不要手工设计 RoPE/NoPE 层位置：实验显示 QDecay 自动学到第一层是 NoPE，优于常见后置 NoPE 的混合设计；如果业务上已有 sliding-window
  + full-attention 混合，可直接在所有层用 QDecay 替代手工位置编码，训练和推理更简单且 LM 与召回同时提升。

  - 注意 multiplicative decay 的陷阱：Wall/PaTH 等乘性 decay 会把旧 key 拉向非零均匀权重，导致长上下文被 stale
  keys 淹没；如果要用乘性 gate，建议同时保留 additive decay 提供真正的 forgetting。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

## 动机
位置编码在长上下文存在明显 trade-off：RoPE 外推差；ALiBi/FoX 等 decay 编码外推稳定但会遗忘远距离信息；NoPE 保留所有 token 可达但语言建模差。现有 decay 都是 write-time 机制：过去 token 的衰减在写入 cache 时已经固定，后续任何 query 都无法恢复。然而不同 query 需求不同：局部预测需要 recency，长程检索需要 NoPE。既然 attention 保留完整 cache，每个 query 本可以在 read-time 自行决定衰减强度。

## 方法关键点
- QDecay 控制器：对任意 additive decay bias `bij`，注意力 logit 改为 `s_ij = q_i^T k_j + bij * δ_i`，其中 `δ_i ≥ 0` 由当前 token 的 hidden state 经 ReLU 线性投影得到。
- `δ_i = 0` 完全移除 decay，恢复 NoPE；`δ_i = 1` 保持原衰减；`δ_i > 1` 增强 recency。每个 query 逐 token 独立决策。
- 实例化 QDecay-ALiBi：`b_ij = -γ(i-j)`，合并为 `α_i = γδ_i`。每头 γ 学习，初始化为几何分布 1/2~1/128；controller 初始 `w=0, c=1`，使训练起始等价 ALiBi。
- 每层只增加一个线性投影和每头一个标量，参数 <0.1%；用 FlexAttention tile-wise 计算 bias，不需要物化 N×N 矩阵，兼容 FlashAttention-3。
- 与 CABLE 的关键差异：ReLU 允许精确为零，softplus 只能逼近零；消融显示禁止精确归零会显著损害长程召回。

## 关键结果
- MQAR 合成召回：4K 训练，测试到 100× 长度仍接近 100%，其他位置编码失败。
- 短上下文 800M：LM ppl 16.2 与 FoX 并列，好于 RoPE 18.0；短程 recall 56.6 vs RoPE 54.1。
- RULER 长程召回：32K/64K 平均至少高出所有 baseline 17 个绝对点；128K 扩展后 S-NIAH 52.0，是 RoPE YaRN 20.0 的 2.6 倍。
- pg19 外推：64K（16× 训练长度）累积 log PPL 保持稳定在 2.7 左右，其他编码退化。
- LongBench 超 4K 的 9 个设置中 8 个最佳。

**最值得记住的一句话：给每个 query 一个可关闭的 read-time decay 开关，让模型自己决定何时遗忘，而不是在 write-time 永久丢失远距离信息。**

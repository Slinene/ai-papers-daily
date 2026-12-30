---
title: 'Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers'
title_zh: 无位置嵌入的位置：NoPE Transformer 中的方向性机制
authors:
- Matan Avitan
- Ido Nachum
- Yanai Elazar
- Yoav Goldberg
affiliations:
- Bar-Ilan University
- University of Haifa
- Allen Institute for Artificial Intelligence
arxiv_id: '2612.41896'
url: https://arxiv.org/abs/2612.41896
pdf_url: https://arxiv.org/pdf/2612.41896
published: '2026-12-24'
collected: '2026-12-30'
category: LLM
direction: NoPE 位置编码机制 · 可解释性
tags:
- NoPE
- Positional Encoding
- Transformer
- Interpretability
- Causal Attention
- LayerNorm
one_liner: 揭示 NoPE Transformer 通过 BOS token 注意力权重 k/(k+i) 编码绝对位置的两层机制
practical_value: '- 若业务中训练 NoPE 的序列模型（如用户行为序列、会话内 item 序列），可检查 BOS/CLS token 注意力权重是否呈现
  k/(k+i) 衰减，作为位置编码能力的诊断指标；若权重大幅偏离，可能需要调整 BOS token 初始化或注意力结构。

  - 设计生成式推荐或 query 预训练时，可以显式利用共享起始 token 作为位置载体：在输入前加一个 BOS/CLS token，并在前两层检查其 attention
  weight 模式；这比额外 position embedding 轻量且对长序列外推友好。

  - LayerNorm 会移除 token 尺度信号，因此做模型可解释性或探针时，不要依赖注意力方差幅值，应关注方向性特征（投影到特定方向后的值）更稳定。

  - 对于长序列/流式会话，BOS 注意力权重 k/(k+i) 随位置趋近 0，绝对位置信号会衰减；若业务强依赖绝对位置（如会话内第几个行为），可考虑周期性 reset
  BOS token 或加入轻量位置偏置。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：NoPE 的自回归 Transformer 能恢复绝对位置，但此前归因于因果注意力造成的位置相关方差信号，忽略了 LayerNorm 会移除每个 token 的尺度，难以解释位置信息如何保存。

方法关键点：识别出两层机制。BOS token 参与每个 prefix，第一层 attention 将 BOS 方向写入所有位置；第一层 MLP 与后续 LayerNorm 使 BOS 投影在后续 token 上近似常数，而在 BOS 处保持独特。第二层中，每个额外 token 对注意力分母的贡献大致相同，因此 BOS 分配到的注意力份额随位置 i 单调下降，权重遵循 k/(k+i)（固定 k）。attention 输出混合 BOS 与后续 token 的 value，投影到 BOS 方向后该权重可被下游层读取。

结果：在 position-prediction loss 和 next-token-prediction loss 训练的 NoPE decoder 上，通过测量与干预实验验证该机制确实涌现，三个训练模型均成立。

---
title: Letting LLMs' Own Predictions Guide Context Compression through Attention Write
  Projections
title_zh: 通过注意力写入投影让 LLM 自身预测引导上下文压缩
authors:
- Yong Zhang
- Zhuochun Li
- Kainan Liu
- Zhigen Li
- Ning Cheng
- Yun Zhu
- Yanmeng Wang
- Shaojun Wang
- Jing Xiao
affiliations:
- Ping An Technology (Shenzhen) Co., Ltd.
- University of Pittsburgh
arxiv_id: '2612.48986'
url: https://arxiv.org/abs/2612.48986
pdf_url: https://arxiv.org/pdf/2612.48986
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM 上下文压缩 · 训练-free 证据选择
tags:
- Context Compression
- Attention Write
- Gradient Projection
- Training-free
- LLM Inference
one_liner: 训练-free 上下文压缩器 WriteAlign 利用 LLM 对下一 token 预测的梯度投影注意力写入，筛选支持证据
practical_value: '- 可将 WriteAlign 的思路迁移到长上下文 RAG：用模型对最终答案或下一 token 的预测梯度，给检索到的文档、用户评论或商品描述打分，只保留高相关性片段，降低
  LLM 调用 token 成本和首 token 延迟。

  - 训练-free 且仅需一次 prefill，适合在线推理：在电商 Agent 解析长会话历史或广告文案长素材时，先用该方法裁剪上下文，再送入生成模型，可平衡效果与延迟。

  - 实现时注意正负投影都可能对应重要证据，聚合时应使用绝对值求和，避免方向相反的信号相互抵消。

  - 该方法不依赖额外训练数据，可直接嵌入现有推荐/搜索系统中对长文本证据的快速筛选模块，减少无关信息对下游模型预测的干扰。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：长上下文推理成本高，且无关信息会干扰 LLM 预测。现有压缩方法基于注意力权重、检索相关性或 token 可预测性，但注意力权重只说明模型“看哪里”，不说明写入 residual stream 的内容是否与其预测一致。作者发现，同等强度的注意力写入中，与模型预测对齐更好的句子更可能包含支持证据。

**方法**：提出 WriteAlign，训练-free 压缩器。对每个 attention write 投影到“最可能下一 token 的对数概率关于 LM-head 输入的梯度”方向。由于正负投影都可能捕获证据，跨 head 和 layer 求和绝对值以避免相互抵消。评分只需每个上下文窗口一次 prefill，无需反向传播或解码。

**结果**：在 1,500-token 预算下，WriteAlign-4B 在 LongBench 上三个 reader 中两个排名第一；使用 Qwen2.5-7B-Instruct 时，在 4K-32K 输入上平均 TTFT 降低 15%，得分 37.23 对比全上下文的 36.61。

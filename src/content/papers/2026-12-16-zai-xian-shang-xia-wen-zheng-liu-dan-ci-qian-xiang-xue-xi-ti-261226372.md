---
title: 'Online Context Distillation: Learning from a Single Forward Pass'
title_zh: 在线上下文蒸馏：单次前向学习 LoRA 替代长文档缓存
authors:
- Jesper Derehag
affiliations:
- MidBrain AI
arxiv_id: '2612.26372'
url: https://arxiv.org/abs/2612.26372
pdf_url: https://arxiv.org/pdf/2612.26372
published: '2026-12-16'
collected: '2026-12-18'
category: Training
direction: 在线蒸馏与 LoRA 推理加速
tags:
- Context Distillation
- LoRA
- Online Learning
- KV Cache
- LLM Serving
- Inference Optimization
one_liner: 提出在线上下文蒸馏，边推理边学 LoRA 适配器，以极低成本替代长文档 KV cache，精度几乎不损失
practical_value: '- 在高频复用的长文档/系统提示场景（如商品知识库、用户画像、Agent 指令、few-shot 示例），可把固定前缀蒸馏成轻量
  LoRA，替代 KV cache，显著降低显存与 token 成本，提升并发吞吐。

  - 线上持续学习：无需离线训练 pipeline，直接在 serving 流量中更新 adapter，适合电商推荐/Agent 系统中快速适应新知识、新活动，缩短迭代周期。

  - 冷启动与迁移的工程策略：初期保留文档 in-context，约 50 请求后切换到纯 adapter 服务；推理开销仅增加 ~4%，但切换后成本下降 25%-90%，训练成本在
  3 个请求即可回本。

  - 实现上可参考 fused kernel 将注意力计算与岭回归更新融合，避免额外前向/反向；LoRA 仅约 80 MiB，相比 8K token 文档约 1
  GiB KV cache，省出的显存可用于更大 batch 或更大模型。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：长文档 in-context 虽然有效，但每个请求都要缓存 KV，显存和计算成本高；传统 context distillation 需要独立训练 pipeline 和生命周期管理，难以线上应用。

方法关键点：提出在线上下文蒸馏，在正常推理 serving 过程中同时学习 LoRA adapter。初始保留文档 in-context，请求到来时在注意力计算中 mask 文档 token，用 block-wise residual 作为岭回归目标，通过 fused kernel 在单次前向中同时完成推理和 adapter 更新，无需单独训练基础设施。

关键结果数字：在 Mistral-7B 上三个分类任务，用 10% 无文档请求达到 81.6% 准确率，对比文档 in-context 的 81.9%。训练中 fused kernel 比 vLLM 纯推理仅多约 4% 计算；约 50 个请求后接近收敛，可移除文档改为纯 adapter 服务。切换后比静态 KV-cached 文档便宜 26.6%-46.9%，在更现实 cache-hit 场景便宜 75.5%-90%；训练成本在切换后 3 个请求即回本。LoRA adapter 仅约 80 MiB VRAM，而 8K token 文档 KV-cache 约 1 GiB。

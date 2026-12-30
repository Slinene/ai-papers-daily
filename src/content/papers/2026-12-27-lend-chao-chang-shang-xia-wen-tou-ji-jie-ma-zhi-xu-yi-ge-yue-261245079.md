---
title: 'LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader'
title_zh: LEND：超长上下文投机解码只需一个阅读头组
authors:
- Xiaolin Lin
- Jingcun Wang
- Kai-Chiang Wu
- Bing Li
- Grace Li Zhang
affiliations:
- TU Darmstadt
- NYCU
- TU Ilmenau
arxiv_id: '2612.45079'
url: https://arxiv.org/abs/2612.45079
pdf_url: https://arxiv.org/pdf/2612.45079
published: '2026-12-27'
collected: '2026-12-30'
category: LLM
direction: 投机解码 · 长上下文加速
tags:
- Speculative Decoding
- Long Context
- KV Cache
- LLM Inference
- Draft Model
one_liner: 复用目标模型一组注意力头为草稿模型读取远距离上下文，让仅4K训练的并行草稿模型支持到1M token输入
practical_value: '- 电商/Agent 场景部署长上下文 LLM 时，若已有 target model 并引入投机解码，可让草稿模型直接复用 target
  的一组注意力头作为远距离 reader，避免为长上下文单独训练草稿模型，降低训练成本。

  - 固定 KV cache 大小对在线服务很有价值：用户长期行为序列、多轮对话、工具调用轨迹等长输入场景下，不会因输入长度增加而显存线性增长，利于提升并发与稳定性。

  - 该方法与现有并行草稿架构（如 DFlash、DSpark）兼容，训练流程基本不变，易于在 SGLang 等推理框架中快速实验；可尝试将 LEND 接入商品知识问答或会话式推荐
  Agent 的推理加速。

  - 可迁移的观察：target 模型已读取全文，可把其部分注意力头当作上下文摘要或检索的“免费”信号源，减少额外模块设计。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：投机解码中，小 drafter 预测多个 token，target 一次校验。长输入下，drafter 若做全局注意力需要长上下文训练且 KV cache 不断增长；滑动窗口则丢失远距离上下文。

方法关键点：
- 发现 target 模型存在一组注意力头，在生成答案时主要关注答案所在句子，可作为 drafter 的远距离 reader。
- LEND 让 draft 层只关注最近 token，并通过冻结的这组头副本读取 target 的 KV cache 获取远距离上下文。
- 保持 DFlash、DSpark 等并行 drafter 的训练不变：仅用 4K token 长度训练，即可处理最高 1M token 输入，KV cache 大小固定。

结果：
- Qwen3.5-4B 上，LendSpark（DSpark + LEND）在 20 个长输入集（32K 到 1M token）平均接受 4.91 tokens/step，对比 DSpark 为 1.87，长上下文训练为 3.73。
- 约 1M token 时，LendSpark 仍达 3.97–4.31，DSpark 仅 1.18–1.62。
- 在 SGLang 中，从 32K 到 1M，解码速度是单独 target 的 3.1–3.4 倍。

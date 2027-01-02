---
title: 'DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech
  Models'
title_zh: DuplexKV：理解和学习全双工语音模型中的 KV 缓存驱逐
authors:
- Jungwon Choi
- Saehoon Kim
- Byungseok Roh
- Juho Lee
affiliations:
- KAIST AI
- Kakao
arxiv_id: '2612.29415'
url: https://arxiv.org/abs/2612.29415
pdf_url: https://arxiv.org/pdf/2612.29415
published: '2026-12-16'
collected: '2027-01-02'
category: LLM
direction: LLM 高效推理 · KV cache 驱逐
tags:
- KV cache eviction
- full-duplex speech
- L0-regularized gate
- LLM judge
- efficient inference
- spoken dialogue
one_liner: 提出 L0-Gate + JET 训练固定预算下的 KV cache 驱逐策略，在全双工语音模型中优于现有方法
practical_value: '- 多轮对话或在线服务若受 KV cache 内存限制，可训练轻量 gate 联合 backbone 做可学习驱逐，用 L0 正则化在固定预算下优化保留策略，并在推理时融合
  attention 和 recency 先验，比纯启发式更稳。

  - 当 next-token loss 无法反映整体生成质量时，可引入 LLM judge 对最终回复打分并微调策略（JET 思路），适合对话、客服、推荐理由生成等需要整体语义质量的场景。

  - 分析发现 cache 中用户/系统等不同来源 token 的重要性差异大，可借鉴到多轮对话系统：对用户历史、系统历史、指令等 segment 设置差异化缓存预算或优先级，而非统一对待。

  - 在实时流式交互（如直播推荐、语音助手）中，缓存随挂机时间增长而非有效信息量，需要按时长做资源规划，可考虑静音期间的降级采样或压缩策略。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：全双工语音模型同时听和说，每个音频帧都向 KV cache 追加状态，导致缓存随会话时长线性增长，静音期间也不停止。长对话和高并发场景必须固定缓存预算，但现有驱逐策略未考虑 token 内容与来源，且 next-token loss 无法捕捉“抢到话轮但回复内容丢失”的失败。

方法关键点：首先分析 MiniCPM-o 4.5 和 Raon-SpeechChat 两个模型的 cache，发现 token 丢失代价不仅依赖 recency 和累积 attention，还依赖 token 内容以及属于用户还是 agent。基于此提出 DuplexKV：一个轻量 L0-Gate，与 backbone 联合训练，固定 cache 预算下通过 L0 正则化学习保留决策，推理时融合 attention 和 recency 先验；进一步提出 JET（Judged Eviction Tuning），用 LLM judge 对模型实际生成的回复打分来微调 gate，解决 next-token loss 评估失真的问题。

关键结果：在 Full-Duplex-Bench 的用户打断任务上，DuplexKV with JET 在两个 backbone 上取得最高 judge score，即使在小 cache 预算下也几乎响应所有打断，且优势随会话变长而扩大。

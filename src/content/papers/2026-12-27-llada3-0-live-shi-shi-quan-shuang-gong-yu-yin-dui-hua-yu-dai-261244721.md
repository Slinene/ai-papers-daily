---
title: 'LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex'
title_zh: LLaDA3.0-Live：实时全双工语音对话与代理委托模型
authors:
- Haoxing Chen
- Kun Chen
- Xueyi Chen
- Zhiyu Cui
- Jinjie Gu
- Zhangxuan Gu
- Yuge Huang
- Yilei Jiang
- Zhenzhong Lan
- Hao Li
affiliations:
- Ant Group
arxiv_id: '2612.44721'
url: https://arxiv.org/abs/2612.44721
pdf_url: https://arxiv.org/pdf/2612.44721
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: 实时全双工语音对话 · Agent 委托
tags:
- full-duplex speech
- mixture-of-experts
- self-speculative decoding
- streaming TTS
- agent delegation
- real-time interaction
one_liner: 开源全双工语音模型，600ms 打断延迟，支持搜索与计算机操作 agent 委托
practical_value: '- 对话与后台执行解耦：电商导购语音助手或智能客服中，将实时对话流与搜索、推荐、下单等工具调用分离，避免阻塞用户交互，后台任务完成后异步整合信息，提升响应平滑度。

  - Self-speculative decoding：在生成式推荐、搜索词改写等 LLM 推理场景中，可借鉴共享骨干联合训练自回归+block diffusion
  目标，几乎不损失质量前提下显著降低解码延迟，提升在线服务吞吐。

  - 流式语音合成细粒度控制：可用于直播带货虚拟主播、语音评价、广告配音等场景，10ms 首帧延迟和可控韵律/情感/方言能力适合高互动实时营销内容生成。

  - MoE 小激活参数设计：1.3B active 的 MoE 骨干保持模型容量的同时控制推理成本，适合低延迟、高并发的边缘或在线推理服务部署。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：实时语音交互需同时处理听、说和外部代理调用，现有模型在打断处理、延迟和语音表现力上不足。

方法关键点：
- 整合流式音频编码器、7.9B MoE 语言骨干 Thinker（1.3B 激活）和表现力流式音频解码器 Talker。
- 统一因果时间线对齐感知、生成和委派，处理停顿、backchannel 和打断。
- 对话与后台执行/信息整合解耦，支持搜索和 computer-use 代理等复杂委派。
- Thinker 在共享骨干上联合优化自回归和 block diffusion 目标，实现 self-speculative decoding 降延迟。
- Talker 首帧延迟约 10ms，可精细控制韵律、情感、方言和副语言。

关键结果：
- AAIndex Conversational Dynamics 94.3，打断停止延迟 600ms、打断后回复延迟 990ms。
- Full-Duplex-Bench v3 得分 53。
- 流式语音合成质量超过 GPT-Realtime-2。

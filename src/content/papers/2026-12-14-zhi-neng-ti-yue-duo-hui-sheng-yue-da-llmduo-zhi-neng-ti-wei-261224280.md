---
title: 'More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One
  Agent Knows'
title_zh: 智能体越多回声越大：LLM多智能体为何忽视单点独家信息
authors:
- Enhao Huang
- Nanjun Zhou
- Yiming Li
- Mengze Hong
- Benying Tan
- Zhan Qin
- Kui Ren
affiliations:
- State Key Laboratory of Blockchain and Data Security, Zhejiang University
- Nanyang Technological University
- The Hong Kong Polytechnic University
- School of Artificial Intelligence, Guilin University of Electronic Technology
arxiv_id: '2612.24280'
url: https://arxiv.org/abs/2612.24280
pdf_url: https://arxiv.org/pdf/2612.24280
published: '2026-12-14'
collected: '2026-12-17'
category: MultiAgent
direction: 多智能体协作 · 通信去重与罕见信息补盲
tags:
- multi-agent systems
- hidden-profile trap
- communication deduplication
- fingerprint back-channel
- LLM agents
one_liner: 发现多智能体决策中的隐藏画像陷阱，提出8字节指纹回传通道做信息补盲和去重，准确率大幅提升
practical_value: '- 多智能体推荐/搜索 pipeline 中，若各 agent 只输出自己召回或理解的结果再投票，公共热门信号会被重复放大，稀缺但关键的个性化信号易被淹没；可仿照论文做“信息唯一化”，每个
  fact 只进最终决策一次。

  - 工程上可用 8-byte fingerprint 做低开销去重：agent 先广播自己持有的 evidence hash，只转发接收方缺失的 fact；无需训练，可直接加在
  orchestrator-worker 或 latent message 协议上，既省 token 又提升决策质量。

  - 商品推荐、广告出价中的多模型 ensemble 不应简单多数投票；建议增加 side-channel 记录“谁拥有哪些特征/证据”，优先补齐罕见信号，避免
  hidden profile 导致个性化被大众行为覆盖。

  - 可作为多 agent 系统的回归测试：构造 common facts vs rare decisive facts 的 hidden-profile 用例，监控系统扩大
  agent 规模后是否反而变差；论文方法 30%→93.8% 的效果可作 benchmark 参考。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：LLM 多智能体系统在“正确答案依赖的证据分散在少数 agent，而多数 agent 共享错误线索”时，会跟随共享线索，agent 越多越差，对应社会心理学的 hidden-profile trap。

**方法**：将集体决策视为对 agent 消息的真相发现，把失败归因于系统自造的 echo：agent 反复发送接收方已持有的共享事实，使共享事实权重随规模上升。现有方案只从发送方决定说什么，没有让“谁持有什么”可见。引入 back-channel：agent 广播自己事实的 8-byte fingerprint，只转发某些接收方缺失的内容，保证每个 fact 只影响决策一次；无需训练，可插入 textual 或 latent 任意协议。

**结果**：四个模型上，Gemma 准确率从 30.0% 提升到 93.8%，超过十个 baseline；Qwen3.6-Plus 从 20.7% 提升到 96.6%，且 token 消耗更少；17 个 Gemma agent 下准确率仍超 91%，默认方案降至 10.2%。该方法在 orchestrator-worker、latent communication、真实网页文档场景均有效。

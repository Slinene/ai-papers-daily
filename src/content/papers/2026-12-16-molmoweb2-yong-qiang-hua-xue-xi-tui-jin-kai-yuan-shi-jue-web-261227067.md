---
title: 'MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning'
title_zh: MolmoWeb2：用强化学习推进开源视觉 Web 智能体
authors:
- Peter Sushko
- Guang Yang
- Mingqian Zheng
- Shakti Senthil
- Zixian Ma
- Harsh Trivedi
- Taylor Blanton
- Taira Anderson
- Ranjay Krishna
- Noah A. Smith
affiliations:
- Allen Institute for AI
- University of Washington
- Carnegie Mellon University
arxiv_id: '2612.27067'
url: https://arxiv.org/abs/2612.27067
pdf_url: https://arxiv.org/pdf/2612.27067
published: '2026-12-16'
collected: '2026-12-17'
category: Agent
direction: 视觉 Web Agent 强化学习
tags:
- Web Agent
- Reinforcement Learning
- Vision-Language Model
- Open Source
- Training Efficiency
- Safety
one_liner: 开源视觉 Web Agent 家族，在真实网站进行强化学习，2B 消费级可跑，27B 性能接近闭源
practical_value: '- **在线 RL 比静态 SFT 更能解决长程任务**：在真实网站上做强化学习，用单次 LLM 裁判作为任务完成奖励，可以显著降低重复循环（最多
  3.7 倍）并提高最终回答率。电商场景中的自动比价、下单、信息采集 Agent 可以采用类似在线 RL 框架，让模型在真实或高保真模拟环境中通过稀疏奖励学会自纠错。

  - **异步训练循环 + 单次 LLM 裁判**：每步 RL 比同步循环快约 3 倍，工程上可直接复用。对需要快速迭代 Agent 的团队，用 LLM 判断任务是否完成作为奖励，比昂贵的人工标注或复杂
  reward shaping 成本更低、可扩展。

  - **小模型足以支撑浏览器部署**：2B 模型只需 8GB 显存，可以跑在消费级硬件或 Chrome 扩展里。电商场景中需要轻量级交互 Agent 时，可优先考虑小参数视觉语言模型，而不是强行压缩大模型。

  - **安全拒绝数据便宜且对 RL 鲁棒**：在 SFT 阶段混入少量拒绝样本，2B 模型即可拒绝 96.7% 的有害任务，RL 后仅轻微下降。电商客服/购物
  Agent 需要安全边界时，这一做法可以作为低成本安全对齐模板。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：当前最强的 Web Agent 多基于闭源专有模型，开源方案又缺少完整训练细节，从业者难以判断什么真正驱动性能提升。MolmoWeb2 旨在提供一个完全开放、可复现的视觉 Web Agent 家族，覆盖 2B 到 27B 参数，并公开训练数据、代码和 checkpoint。

**方法关键点**：核心是在真实网站上做强化学习，而非仅依赖静态数据 SFT。训练采用异步循环，使用单次调用的 LLM 裁判作为任务完成奖励，相比同步 OpenWebRL 循环每步快约 3 倍。RL 阶段明显修正了 SFT 模型的失败模式：重复循环下降最多 3.7 倍，DeepShop 上从 64.7% 提高到 84.2% 能最终给出答案，且所需步数更少。RL 还涌现出 SFT 未有的行为，例如回溯纠错，且每步推理量增加 3-4 倍。安全方面，只需在 SFT 中加入少量拒绝数据，2B 模型就能拒绝 96.7% 的有害任务，RL 后仅略有下降。

**关键结果**：MolmoWeb2-27B 在 Online-Mind2Web 上达到 75.3%，在长程任务基准 Odysseys 上完美解决 46.0% 的任务，与 GPT-6.2 Astra 和 Fable 5.2 竞争；2B 模型是已发布的最小 Web Agent，仅需 8GB 显存即可在消费级硬件运行。开放包括模型、中间检查点、数据和 Chrome 扩展。

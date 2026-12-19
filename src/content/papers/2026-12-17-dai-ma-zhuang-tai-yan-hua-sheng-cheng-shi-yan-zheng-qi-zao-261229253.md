---
title: Generative Verification of Evolving Code States for Early Feedback and RL Rewards
title_zh: 代码状态演化生成式验证器：早期反馈与 RL 奖励
authors:
- Zihan Ma
- Taolin Zhang
- Jiahao Wang
- Shudong Liu
- Jiashuai Liu
- Yifei Li
- Zhuoyi Lin
- Minnan Luo
affiliations:
- Xi'an Jiaotong University
- Nanyang Technological University
- University of Macau
- A*STAR
arxiv_id: '2612.29253'
url: https://arxiv.org/abs/2612.29253
pdf_url: https://arxiv.org/pdf/2612.29253
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: 代码状态生成式验证与 RL 奖励
tags:
- Generative Verifier
- RL Reward
- Code Generation
- Structured Prediction
- Early Feedback
one_liner: 用生成式验证器输出判决、理由和修复区域，填补执行反馈真空并替代重复测试
practical_value: '- 生成式验证器输出结构化三元素（rationale、修复区域、verdict），比标量 reward 提供更细粒度反馈；在电商
  Agent 或推荐链路中，可用于对中间决策（如 query 改写、候选选择）做低成本评判，而不只依赖最终转化。

  - 利用执行结果和成功修复 diff 构造监督信号，再用两阶段 field-wise 优化解耦 verdict 与 region 学习；可借鉴将延迟业务结果（点击、成交）反投影为中间状态的弱标注，训练轻量判别器。

  - 小模型验证器可替代昂贵的 frontier model 评估或模拟环境重复执行，适合线上对候选 set 做快速剪枝；在推荐/搜索场景可替换部分 A/B 或采样评估。

  - 验证器的 verdict 用于 RL reward，能改善 candidate selection 并区分成功编辑；类似做法可迁移到 Agent 多步决策的
  reward shaping，减少对最终稀疏奖励的依赖。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：代码生成中的决策是代码状态序列，RL 需要可靠反馈，但测试反馈存在明显缺口——短测试前缀导致候选并列、深测试延迟高、中间编辑没有可运行入口、逐步查询大模型成本过高。

方法关键点：CodeVerifier 是一个生成式验证器，对最终测试前的代码状态输出三部分：rationale、修复相关的行区域、verdict。监督来自两类证据：执行结果表示状态成功与否；成功修复表示失败状态必须修改的位置。两阶段 procedure 把这些证据投影为结构化 targets，verdict 和 regions 使用独立的 field-wise 信号优化。这样把最终执行信号和修复 diff 转化为可学习的早期反馈，使 9B 模型能替代大规模执行测试。

关键结果：CodeVerifier 比同规模 prompting judges 高 3.2 个点，比相近规模的标量 reward models 高 12 个点以上，9B 模型超过 397B teacher。在 LiveCodeBench 残余错误上，一个 9B 判决可匹配 8 个额外测试；在 TACO 最难切片上，匹配召回的执行方式即使理想化 64 路并行也慢 6.5 倍。用作 reward 时，能改善候选选择、区分成功编辑并提高最终任务成功率，替代重复执行。

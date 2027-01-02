---
title: 'Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time
  Dual-Brain Voice Agents'
title_zh: 实时双脑语音Agent统一数据、后训练与评估框架
authors:
- Yangzhuo Li
- Yifu Chen
- Shengpeng Ji
- Shangyue Jia
- Hongchen Pan
- Changhao Pan
- Jingyu Lu
- Tianle Liang
- Haorong Ying
- Wenrui Liu
affiliations:
- Xiamen University
- Zhejiang University
- Nanjing University
- Hong Kong University of Science and Technology
- University of Science and Technology of China
arxiv_id: '2612.41890'
url: https://arxiv.org/abs/2612.41890
pdf_url: https://arxiv.org/pdf/2612.41890
published: '2026-12-25'
collected: '2027-01-02'
category: Agent
direction: 实时语音 Agent 数据/训练/评测
tags:
- voice-agent
- post-training
- RL
- data-synthesis
- evaluation
- full-duplex
one_liner: 统一语音Agent数据合成、后训练与评估框架，实现实时双脑架构并匹配前沿闭源模型
practical_value: '- 双脑分离架构可迁移到语音导购/客服：前端流式语音交互低延迟，后端异步工具调用与决策分离，减少用户等待；在电商场景可设计类似的“前台响应+后台商品检索/比价”解耦。

  - 利用live-execution用户模拟器生成带环境约束和依赖关系的训练数据，可借鉴到对话策略或工具调用Agent的数据增广，解决真实交互数据获取难的问题。

  - Predicate Graph过程奖励 + Sibling Branching反事实回放，对稀疏奖励、错误归因问题有效，可直接用于优化推荐/广告Agent中的多步工具调用策略。

  - harness-agnostic的评估方式把前端语音能力和后端任务能力解耦，便于在复杂Agent系统中定位是口语理解还是任务规划出了问题，适合推荐系统多模块联调。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

动机：实时语音Agent需要协同全双工前端与异步通用后端，但缺少统一的数据合成、后训练和评测框架。

方法关键点：
- WavAgentBench包含1,007个真实沙箱实例（749单轮快照+258端到端任务），采用harness-agnostic设计，解耦评估独立前端、跨模型泛化及完整系统（直接对话/本地工具/异步委派）。
- 数据构建采用live-execution闭环流水线：离线用户行为规范编码任务约束、知识边界与依赖节点，在线agentic用户模拟器生成实时语音指令，并探索node-free模拟后端用于低资源训练。
- 后训练分多阶段混合SFT与在线RL，提出Predicate Graph过程奖励 + Sibling Branching反事实回放，解决稀疏终局奖励分配、节点关键性区分和跨harness致命委派错误归因。

关键结果：后训练模型显著超越基座，并在WavAgentBench上匹配前沿闭源实时语音模型，同时保留基础口语和全双工能力；完整框架、数据与模型权重已开源。

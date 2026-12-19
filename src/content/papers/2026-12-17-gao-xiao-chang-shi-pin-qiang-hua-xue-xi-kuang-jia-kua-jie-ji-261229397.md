---
title: 'EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution
  Orchestration'
title_zh: 高效长视频强化学习框架：跨阶段执行编排实现计算复用
authors:
- Fanzhe Yan
- An Wang
- Hankun Dai
- Ming Hu
- Jiaqi Yu
- Xuanyu Zheng
- Kaiyu Jiang
- Bin Wen
- Lin Wang
- Chengru Song
affiliations:
- KlingAI Research
arxiv_id: '2612.29397'
url: https://arxiv.org/abs/2612.29397
pdf_url: https://arxiv.org/pdf/2612.29397
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: 长视频 RL 训练效率优化
tags:
- Long-video RL
- GRPO
- Computation Reuse
- KV Cache
- Context Parallelism
- Vision-Language Model
one_liner: 提出 EVidRL 框架，通过跨阶段计算复用将 305B 长视频 RL 训练端到端加速约 2.9 倍
practical_value: '- 在使用 GRPO 等多轨迹 RL 训练生成式推荐或 Agent 时，若多个采样轨迹共享相同的多模态前缀（商品图、视频、用户历史），可将该前缀的视觉编码和
  prefix KV cache 在组内复用，避免每条轨迹重复计算，显著降低训练成本。

  - 跨阶段复用：rollout 阶段生成的视觉特征或语义 embedding 直接缓存用于后续训练阶段，避免重复前向计算；在线上推理中，对热门商品或高频视频片段可预计算视觉特征，减少实时推理开销。

  - prompt-affinity routing：在推理服务中，将具有相同或相似多模态前缀的请求（如同一商品详情页、同一视频或同一用户上下文）路由到同一副本，利用
  prefix cache 提高 KV 命中率，降低首 token 延迟和显存占用。

  - 分布式 shared-prefix training 结合上下文并行和压缩注意力，对长序列多模态训练（长视频推荐、视频问答 Agent）可借鉴其并行策略，减少长上下文中的注意力冗余，提升训练吞吐。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**  
长视频强化学习（RL）是提升 VLM 在电影理解、视频问答等任务上视觉推理能力的重要路径，但视觉上下文可达数万 token，训练代价极高。GRPO 等 group-based RL 算法会为同一 prompt 采样多条轨迹，这些轨迹共享完全相同的视觉前缀，仅生成回复不同，现有系统却以单轨迹粒度执行，产生大量冗余计算，且缺乏跨轨迹、跨引擎、跨副本的统一复用机制。

**方法关键点**  
EVidRL 提出冗余感知的执行框架，协调整个 RL pipeline 的计算复用，包含三个互补技术：  
1. **分布式共享前缀训练**：针对压缩注意力在上下文并行下进行定制，使同一 group 内的多条轨迹共享视觉前缀的注意力计算和 KV cache。  
2. **跨引擎视觉特征复用**：在 rollout 与训练阶段之间复用视觉编码特征，避免重复前向。  
3. **prompt-affinity 路由**：将具有相似 prompt 的请求路由到同一推理副本，提升视觉特征和 prefix KV cache 的命中率。

**关键结果**  
在 305B 规模的 DeepSeek-V4-Flash-Vision 模型上，两个不同实验配置下，EVidRL 相对 verl 0.9.1 基线分别取得 **2.94×** 和 **2.90×** 的端到端加速。

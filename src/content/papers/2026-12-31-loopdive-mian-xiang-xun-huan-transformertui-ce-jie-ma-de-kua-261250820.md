---
title: 'LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers'
title_zh: LoopDive：面向循环Transformer推测解码的跨深度耦合加速
authors:
- Muhan Xiao
- Shijian Li
affiliations:
- College of Artificial Intelligence, Zhejiang University
- College of Computer Science and Technology, Zhejiang University
arxiv_id: '2612.50820'
url: https://arxiv.org/abs/2612.50820
pdf_url: https://arxiv.org/pdf/2612.50820
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 循环Transformer 推测解码加速
tags:
- Speculative Decoding
- Looped Transformers
- Inference Acceleration
- Sampling
- LLM
one_liner: 提出LoopDive，在循环Transformer推测解码中预览验证边界并提前起草，保持采样分布并提升加速
practical_value: '- 若线上生成式推荐/Agent使用权重共享的循环Transformer（如R-Llama），可借鉴LoopDive的跨深度耦合推理：在验证阶段中途预览接受边界，把剩余调用用于起草下一块，减少等待，降低在线延迟。

  - 采样一致性trick：保留采样边界当其概率超过保留均匀高度，能保持精确自回归采样分布；对需要多样性的推荐文案、搜索query生成，可直接复用该无损加速方法。

  - 工程实现上，循环模型可将不同token的不同深度pass合并进同一kernel调用，利用权重读取主导成本，减少kernel启动次数；这与Huginn等框架结合，能获得额外吞吐提升。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：循环Transformer通过跨深度重用层增加容量，但每次深度调用带来延迟。推测解码中验证和起草可并行，但需提前预测验证者会接受多少个token以及下一个token；边界难预测，猜错浪费起草，等待则减少准备时间。

**方法**：LoopDive基于“边界难预测但易保持”的观察，在验证阶段中途预览边界，利用剩余调用起草下一块。采样时，若采样的边界概率超过一个保留均匀高度，则保持该边界，最大化连续检查之间的一致性，同时保持精确自回归采样。

**结果**：在相同起草器权重和运行时间下，Huginn模型的几何平均加速从LoopMax的7.32×提升到8.80×；在R-Llama、Ouro-2.6B、Ouro-1.4B等循环模型上也取得一致提升（最高+39.5%）。

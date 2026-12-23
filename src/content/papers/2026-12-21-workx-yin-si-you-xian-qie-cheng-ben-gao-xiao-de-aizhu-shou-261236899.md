---
title: 'WorkX: A Privacy-first and Cost-efficient AI Assistant'
title_zh: WorkX：隐私优先且成本高效的AI助手
authors:
- DreamX Team
- Yong Wang
- Xiangxiang Chu
- Ziyu Ma
- Bin He
- Xuecai Hu
- Renda Li
- Yiming Hu
- Hailang Huang
- Fei Wei
affiliations:
- AMAP, Alibaba Group
arxiv_id: '2612.36899'
url: https://arxiv.org/abs/2612.36899
pdf_url: https://arxiv.org/pdf/2612.36899
published: '2026-12-21'
collected: '2026-12-23'
category: Agent
direction: 桌面Agent本地-云端混合推理优化
tags:
- Desktop Agent
- On-device Inference
- Hybrid Inference
- Speculative Decoding
- Quantization
- Privacy
one_liner: 本地-云端混合推理桌面Agent，按复杂度路由模型并优化端侧推理效率
practical_value: '- 本地-云端路由策略：根据推理复杂度和预期工具调用选择模型，可借鉴到电商/推荐的Agent工作流，简单意图识别或查询改写用端侧小模型，复杂生成与多步推理才调用云端大模型，降低API成本与延迟。

  - 共享执行历史+模型专属上下文：在多模型切换时保持同一份共享历史，按不同token预算增量更新各模型上下文，适合混合LLM架构或多Agent场景，避免重复处理对话历史，提升上下文利用效率。

  - 端侧推理优化组合：混合精度量化、投机解码、层次化状态缓存、自适应热控制，这些工程手段可直接用于部署端侧LLM或小模型，尤其在资源受限的客户端环境，解码速度可提升2.8-3.4倍。

  - 实时用户干预机制：统一展示工具调用和生成产物，让用户随时纠正中间步骤，可迁移到对话式推荐或Agent系统，提升可控性和用户体验。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：桌面Agent日益依赖云端推理，带来隐私风险和推理成本问题。端侧模型能处理部分任务，但复杂长程任务需要本地与云端能力互补。

**方法关键点**：WorkX集成端侧与云端推理，每轮根据推理复杂度和预期工具使用动态选择模型。在共享执行历史上维护模型专属工作上下文，支持跨模型切换时的增量上下文更新，适应不同token预算。桌面客户端提供统一的工具调用与生成产物视图，用户可实时干预任务。为在消费设备上高效推理，组合混合精度量化、投机解码、层次化状态缓存和自适应热控制。

**关键结果数字**：在九个模拟多轮对话中，混合推理相比纯云端减少42.61%云端token消耗和38.05%预估API费用，综合得分从95.53降至86.44。端侧测试中，优化使解码速度在LFM3-1.7B上提升2.83×，在MiniCPM-V-4.7-35B-A3B上提升3.40×（相对BF16基线）。本地-云端协作可在任务性能与推理效率间取得平衡。

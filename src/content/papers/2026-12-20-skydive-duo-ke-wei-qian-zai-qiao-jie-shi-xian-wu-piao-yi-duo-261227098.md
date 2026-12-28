---
title: 'Skydive Duo: Bridge, Don''t Swallow -- Differentiable Latent Bridging for
  Drift-Free Multimodality and Full-Duplex Speech'
title_zh: Skydive Duo：可微潜在桥接实现无漂移多模态与全双工语音
authors:
- Qize Yu
- Ziteng Cui
- Yue Chen
- Hongming Chen
- Haojun Zhang
- Duyu Chen
- Jiarui Lu
- Wenxuan Song
- Yan Qin
- Minghua He
affiliations:
- XPeng Inc.
- Peking University
- The University of Hong Kong
- Chinese Academy of Sciences
- National University of Singapore
arxiv_id: '2612.27098'
url: https://arxiv.org/abs/2612.27098
pdf_url: https://arxiv.org/pdf/2612.27098
published: '2026-12-20'
collected: '2026-12-28'
category: Multimodal
direction: 多模态 LLM 可微桥接
tags:
- differentiable latent bridging
- full-duplex speech
- frozen LLM
- low-rank adaptation
- multimodal
one_liner: 冻结 LLM 加低秩潜在桥接，以 <1% 参数更新实现零漂移全双工语音，超越 130B 单体模型
practical_value: '- 冻结大模型主干，只训练逐层低秩加法投影（类似 LoRA 但逐层作用于激活）来接入新模态（图像/音频/视频），可在不伤害原有推理/排序能力的前提下扩展多模态输入，适合已有线上大模型不想重训的场景。

  - 状态隔离的锁步流设计：将并发行为流（如用户实时点击流、会话上下文、生成解释文案）拆成不同状态通道，共享同一冻结 LLM 与轻量塔，可避免多任务之间的历史干扰，同时节省参数。

  - 全双工参数对称（权重共享）减少 44.7% 可训练参数，可用于多模态输入输出共享适配器，降低 GPU 显存和训练成本；silence gating 非破坏性门控可处理流式推荐中信号缺失的时刻，不产生无效更新。

  - 梯度可微桥接保留端到端梯度，比离散文本中继更适合需要传播细粒度反馈（如 CTR、排序损失）到上游感知模块的场景。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**  
现有多模态桥接方式要么让 LLM 直接吞原始 token（暴力对齐）损害推理，要么通过离散文本中继丢失副语言线索、切断梯度、强制轮流等待。  

**方法关键点**  
- 提出可微潜在桥接框架 Skydive Duo：冻结 LLM（27B/313B MoE），仅训练轻量语音塔与逐层低秩加法投影（CrossLink），不改变文本路径。  
- 将同一冻结 LLM 和共享语音塔复用于四个状态隔离锁步流（Listen/Think/Gate/Speak），用自然双轨对话与非破坏性 silence gating 训练，支持全双工并发听与说。  
- 全双工权重对称共享，进一步减少可训练参数 44.7%。  

**关键结果数字**  
- 更新参数 <1%，零文本路径漂移，4.30 倍实时统一语音理解与合成，160 ms 首次音频响应。  
- 在听写流文本输出关闭时，潜在桥接仍能回答未见口语查询，组合冻结语音专家超越 130B 单体 Chimera-130B；耦合冻结 Wan2.1 视频扩散与 100% 冻结 pi0.5 策略，LIBERO 错误降低 15.0%。

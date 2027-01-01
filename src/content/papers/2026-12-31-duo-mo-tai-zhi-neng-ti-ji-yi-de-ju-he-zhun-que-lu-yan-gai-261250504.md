---
title: What Aggregate Accuracy Hides in Multimodal Agent Memory
title_zh: 多模态智能体记忆的聚合准确率掩盖了什么
authors:
- Congwen Liang
- Quan Zhou
- Yaoyu Jiang
- Zijun Long
affiliations:
- Hunan University
arxiv_id: '2612.50504'
url: https://arxiv.org/abs/2612.50504
pdf_url: https://arxiv.org/pdf/2612.50504
published: '2026-12-31'
collected: '2027-01-01'
category: Eval
direction: 多模态 Agent 记忆评估与诊断
tags:
- Multimodal Agents
- Memory Evaluation
- Intervention-based Eval
- Vision-Language Models
- Answer Change Analysis
one_liner: 提出 MM-MemAudit 干预式评估，揭示多模态记忆在存储、检索与推理各阶段的隐藏瓶颈。
practical_value: '- 做记忆/检索模块 A/B 时不要只看 aggregate accuracy：对齐 budgets、cutoffs、captioners
  后再比较，否则会因答案翻转相互抵消而出现排名反转；建议引入 answer-change 和 flip 分析，尤其在电商多模态商品记忆或对话状态记忆评测中。

  - 多模态检索可借鉴“text-only 先答，不确定再加载图片”的策略：在 WorldMemArena 上仅调用 21.2% 图片，却比纯文本和全量图像分别高
  2.8/1.7pp。电商商品问答或导购 Agent 中，对于大量纯文本可解的 query，直接用商品文本特征可省视觉编码成本并避免视觉信息干扰。

  - 记忆存储优先保留原始记录或 raw pointers，而不是花 3–4 倍 token 做摘要却无收益。类似 RAG 中避免过度摘要，建议在受控预算下采用
  source-preserving 的轻量重开策略，保留原始商品描述或交互日志。

  - 直接给 ground-truth 状态历史仍有 69%–83% 错误，说明瓶颈在状态转移推理而非检索精度。若业务中多轮对话状态准确率卡住，应加强 reasoning
  能力或状态更新训练，而不是一味提升记忆检索 recall。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**
单一端到端准确率已成为多模态 Agent 记忆的事实标准，但它会混淆不同设置，在聚合时抵消相反的答案变化，并掩盖存储、检索与推理各阶段的错误。直接查看存储文本既难以泛化到图、分层摘要和视觉指针，也无法刻画图像与文本在受限预算下的交互。

**方法关键点**
MM-MemAudit 是一种基于干预的评估框架，通过以下方式定位失败：在匹配的 cutoffs 和 budgets 下测试答案变化、控制图像加载、直接注入 ground-truth 历史。在 11 个系统、3 个开源 VLM、4 个 benchmark 上评估。

**关键结果数字**
- 存储：对齐 cutoffs 和 captioners 后，5 个 8B 摘要 Agent 在 20 组比较中多花 3–4 倍 write tokens，却未能超过 source-preserving 的 LiteReopen；8K online cap 下 raw pointers 仍具竞争力。
- 检索：raw frames 仅带来 +0.6pp 平均准确率，但翻转 20.8% 答案，其中 76.5% 在子任务内相互抵消；图像能恢复视觉细节但干扰纯文本可解查询。采用“text-only 不确定才加载图像”，在 2987 条 held-out 查询上比 text-only 和 always-image 分别高 2.8/1.7pp，只调用 21.2% 图片。
- 推理：即使直接提供完整状态转移历史，各系统 69%–83% 的错误仍存在，说明主要瓶颈在状态推理。

评估应超越单分数排名，走向答案变化与 ground-truth 历史检查，引导系统保留原始记录、选择性检索图像并强化状态推理。

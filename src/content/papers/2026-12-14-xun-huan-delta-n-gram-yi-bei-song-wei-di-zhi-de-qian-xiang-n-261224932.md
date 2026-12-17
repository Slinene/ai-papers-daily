---
title: 'Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram
  Memory'
title_zh: 循环 Delta N-gram：以背诵为地址的前向写入 N-gram 记忆
authors:
- Hao Wu
affiliations:
- Illinois Institute of Technology
arxiv_id: '2612.24932'
url: https://arxiv.org/abs/2612.24932
pdf_url: https://arxiv.org/pdf/2612.24932
published: '2026-12-14'
collected: '2026-12-17'
category: LLM
direction: 冻结 LLM 的稀疏 N-gram 记忆读写
tags:
- Delta N-gram
- frozen LLM
- memory
- retrieval-free QA
- sparse table
- continual learning
one_liner: 冻结 LLM 下前向写入 1-3-gram 表，解码时用生成 token 作为地址召回事实，实现无上下文问答
practical_value: '- 冻结大模型 + 外部稀疏 N-gram 表可在线写入新知识而不改权重，适合电商场景中高频变化的活动规则、商品属性、用户临时偏好等；写入时用频率惩罚和预算约束控制行间冲突，避免覆盖旧知识，值得在商品知识库或
  query 改写规则上试验。

  - “用生成 token 作为地址”的读取思路可迁移到 Agent 记忆：将用户会话事实写入 n-gram 表，后续 Agent 按当前对话 token 自动召回相关记忆，无需额外检索器；比显式
  RAG 更轻量，但需注意自然文本长链写入易漂移，建议设置回退策略和监控。

  - Bucket-Delta 可视为局部线性 delta-attention，工程上比较容易嵌入现有 Transformer 推理流程，若模型已有 n-gram
  embedding table，只需增加写入与浅层注入逻辑，成本低；但该方法更适合短文本、强模板的记忆问答，直接用于开放域推荐排序风险较高，建议先在小范围规则化场景验证。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：语言模型持续学习要求在不改动骨干权重的前提下吸收新事实。Delta N-gram 曾用前向传播写稀疏表，但读出时依赖复述写入时的原话；本文用自回归生成自身作为记忆地址，形成闭环。

**方法关键点**：
- 冻结骨干，将证据按 128-token 分块编码，写入归一化 1-3-gram 行；使用 frequency-scaled radial cap 和带预算 B 的可微 frequency-priced quadratic program 控制写入。
- 问答时无证据上下文，采用 recite-then-answer 读出：每个生成的 token 在 decoder layer 2 前作为下一个 1-3-gram 地址，从表中拉取存储的 continuation 注入残差流。
- 形式化 discounted least-squares 写入族、预算跨行竞争 Jacobian；将 Bucket-Delta 视作 bucket-local linear delta-attention，并用 binary cosine equivalence 与 bivariate-normal surrogate 实现 frozen expert-code fallback。

**关键结果**：在冻结 Qwen3-8B 的 3,095 个未见问题上，Mean-Slot 答对 499/1,307 记忆题，对比闭卷 21 和全上下文 916（为全上下文记忆增益的 53.4%），比 direct readout 高 17.5 pp；双跳 bAbI QA2 上超过全上下文（66.7% vs 40.0%）。漂移较低（0.0037 nats/token，2.16% flips）。诊断显示单写 vs 16 轮覆盖权衡，并定位自然文本上的三条件失效边界；在 Qwen3.8-Flash-Next 原生表上提升有限，HotpotQA 出现 derailment。

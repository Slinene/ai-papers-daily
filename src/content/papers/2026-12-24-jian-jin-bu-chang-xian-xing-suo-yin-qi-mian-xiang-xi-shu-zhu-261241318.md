---
title: A Progressively Compensated Linear Indexer for Sparse Attention
title_zh: 渐进补偿线性索引器：面向稀疏注意力的高效候选筛选
authors:
- Gramsci Li
- Heng Xu
- Lele Yang
- Zhu Meng
- Fei Su
- Zhicheng Zhao
affiliations:
- Beijing University of Posts and Telecommunications
- Qingcheng.ai
arxiv_id: '2612.41318'
url: https://arxiv.org/abs/2612.41318
pdf_url: https://arxiv.org/pdf/2612.41318
published: '2026-12-24'
collected: '2026-12-25'
category: LLM
direction: 稀疏注意力 · 索引器优化
tags:
- sparse attention
- long context
- indexer
- linear scan
- efficiency
- GLM-5.3
one_liner: 用少数索引头先线性粗筛、再对缩小候选池恢复非线性打分，大幅降低长上下文稀疏注意力索引成本
practical_value: '- 在长用户行为序列或长上下文的推荐/广告排序中，如果使用稀疏注意力，可以采用“少数索引头线性粗筛 → 候选池逐级收缩后恢复非线性精细打分”的两阶段方案，在几乎不损失精度的情况下降低索引器内积计算量。

  - 针对线上长上下文 Agent 或 RAG 场景：利用已完成 query block 的激活率做线性扫描，并用不同 head 在前一块的残差方差选择优先恢复的
  head，可显著降低注意力评分预算。

  - 工程实现上，冻结第一轮 head 顺序（避免动态排序开销）只带来 0.001% 的额外误差，说明可以牺牲少量自适应能力换取确定性推理和更低的运行时开销，适合线上低延迟系统。

  - 如果业务中已部署 GLM-5.3 等带 native indexer 的长上下文模型，PCLI 能直接替换索引器阶段，64K 到百万 token 场景下 prefill
  GPU 时间占比可大幅下降。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：长上下文 LLM 的稀疏注意力依赖 learned indexer 对每一对 query head 和 key 做内积，以筛选出需要完整 attention 的少量 key。在 GLM-5.3、DeepSeek-V3.2 等模型中，索引器成本随上下文增长迅速，从 64K 到约百万 token，GLM-5.2 的索引器占 prefill GPU 时间从 13.7% 升至 73.0%，DeepSeek-V3.2 从 42.6% 升至 90.8%。已有工作尝试用 query 加权和把多 head 扫描压缩为一个内积，但单一线性系数无法表达不同 head 对不同 key 的响应差异，带来排序误差。

**方法关键点**：提出 PCLI 和 PCLI†。PCLI 用线性扫描，利用已完成 query blocks 的激活率做快速初步筛选；PCLI† 在逐步缩小的候选池上恢复非线性响应，优先恢复前一个 block 中残差方差最大的 head。这样既保留低成本线性粗筛，又在关键候选上恢复多 head 的非线性打分，减少排序误差。

**关键结果**：在 24 个 held-out LongBench v2 上下文上用 GLM-5.3 测试，PCLI† 在相同估计评分预算下，将平均相对注意力输出误差从 0.162% 降至 0.035%；冻结第一轮 head 顺序给出 0.036% 误差，几乎不损失精度。结果说明少数索引头即可有效引导剪枝，即使最终选择仍需要所有 head。

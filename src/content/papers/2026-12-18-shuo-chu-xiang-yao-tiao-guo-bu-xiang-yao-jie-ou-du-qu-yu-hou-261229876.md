---
title: 'Say What You Want, Skip What You Don''t: Steering Generative Recommenders
  via Decoupled Reading and Descendant Look-Ahead'
title_zh: 说出想要、跳过不想要：解耦读取与后代前瞻的生成式推荐控制
authors:
- Kairan Zhang
- Haoran Wang
- Xiongfeng Shan
- Hanchong Chen
- Xing Tang
- Xiuqiang He
affiliations:
- City University of Hong Kong
- Shenzhen Technology University
- The Hong Kong Polytechnic University
arxiv_id: '2612.29876'
url: https://arxiv.org/abs/2612.29876
pdf_url: https://arxiv.org/pdf/2612.29876
published: '2026-12-18'
collected: '2026-12-21'
category: GenRec
direction: 生成式推荐 · 解码期偏好控制
tags:
- Generative Recommendation
- Semantic ID
- Decoding-Time Control
- NLI
- Beam Search
- Negative Preferences
one_liner: 用冻结 backbone + NLI Reader + trie 后代前瞻实现正负偏好可控生成式推荐
practical_value: '- 在电商/推荐中若要做生成式推荐的自然语言控制，优先选择冻结 backbone + 独立 request reader 的架构；避免用请求-物品序列
  fine-tune 生成模型，因为会损害否定/隐式拒绝理解，且会偏移无条件推荐精度。

  - 利用 Semantic ID 有限 trie 的特性，在 beam search 每一层对候选前缀的真实后代做平滑最大聚合（属性得分 + 共访信号），而不是只在最后叶子打分或硬
  mask；这能显著降低 early beam pruning，提升 list 级满足率。

  - 将用户历史共访作为个性化 tie-breaker 注入解码：当属性约束很强时，前缀势能可能让用户无关的稠密子树占优，此时加 recency-weighted
  co-visitation support 能恢复 ranking 质量。

  - 工程上要求 controller 只消费 next-token logprobs 和 trie 边，不出碰 backbone hidden states；这样可跨
  TIGER / MiniOneRec / OneRec 等不同生成架构和域迁移，仅替换 catalog 描述和共访矩阵，无需重训。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：用户会临时表达自然语言偏好，包含“不要 X”“想看轻松、不看政治”等否定与混合约束。生成式推荐器把物品当 Semantic ID 自回归解码，但直接 fine-tune 会破坏负向理解：诊断中 held-out 否定习惯极性准确率从 67.6% 跌到 40.0%，单极性控制器也不能表达“要 X 避 Y”。需要一种不改 backbone、又能处理正负组合的解码期控制方法。

**方法关键点**：
- ReqSteer 保持推荐 backbone 冻结，通过 Compositional Request Reader 做文本蕴含：为每个 catalog 属性打分 mention / want / avoid，并用 count head 预测偏好数 m∈{0,1,2}，构造 facet-centered signed weights；不接入推荐梯度，避免表征侵蚀。
- 由于 SID 是有限 trie，Cumulative Descendant Look-Ahead 在每个内部前缀对真实后代 item 做 log-mean-exp（τ=0.25）聚合，把属性亲和度作为 beam search 的 step bonus，避免仅用 leaf score 导致的 early beam pruning。
- Co-Visitation History Support 用训练交互的 item co-visitation 矩阵（popularity-smoothed, recency-weighted）在 look-ahead 和 terminal rerank 中注入用户历史证据，解决前缀势能不区分用户的问题。
- 仅通过 next-token log-prob 和 trie 边接入，转移时只换 catalog 描述、SID trie 和 co-visitation 矩阵，零权重更新。

**关键实验**：MIND、Amazon Beauty、ML-25M，backbone MiniOneRec/Qwen2.5-0.5B，beam=50。ReqSteer 在三个域冻结控制器中取得最高 POS satisfaction；Beauty AllSat 69.0%（Leaf-Only 33.8%）；跨五个 backbone 和两个域迁移保持 POS Sat 90.0%-90.4%，而 CRAMER 为 30.0%-73.5%；MIND 双条件 Joint 全面优于 No Control/JAM/CRAMER；间接复述使联合满意度约减半（PP 83.6→45.1%，PN 90.3→44.9%）。

**最值得记住的一句话**：不要为了自然语言控制去 fine-tune 生成式推荐 backbone；用冻结 backbone + 独立 NLI Reader + 有限 trie 上的真实后代前瞻，能更稳地同时处理“要/不要”的混合偏好。

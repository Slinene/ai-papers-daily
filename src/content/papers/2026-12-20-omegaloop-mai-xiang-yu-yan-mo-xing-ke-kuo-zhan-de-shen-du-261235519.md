---
title: 'OmegaLoop: Towards Scalable Deep Looping in Language Models'
title_zh: OmegaLoop：迈向语言模型可扩展的深度循环
authors:
- Jingbo Zhou
- Huan Ma
- Xinjiang Lu
- Yihao Lv
- Zhenghai Chen
- Peixu Wang
- Hua Wu
- Haifeng Wang
affiliations:
- Baidu Large Model Frontier Research Department
arxiv_id: '2612.35519'
url: https://arxiv.org/abs/2612.35519
pdf_url: https://arxiv.org/pdf/2612.35519
published: '2026-12-20'
collected: '2026-12-23'
category: Training
direction: 循环Transformer训练与解码优化
tags:
- Looped Transformers
- Speculative Decoding
- MoE
- Cross-Loop Residual
- Stochastic Loop Training
- Parallel Decoding
one_liner: 提出 OmegaLoop 统一训练与解码方案，让循环 Transformer 深度缩放更可靠高效
practical_value: '- 在线 LLM 生成场景（搜索 suggestion、广告标题、Agent 规划）可考虑循环 Transformer 共享参数增加有效深度，减少参数存储和显存占用；MoE
  0.46B 激活的配置适合在延迟与容量之间做业务侧轻量生成模型。

  - Aggressive Speculative Decoding 思路可复用：用浅层输出作为 draft，深层做验证/修正，能显著降低生成延迟；对低延迟要求高的
  query 推荐、商品文案生成尤其可先把浅层候选直接返回或快速过滤。

  - Stochastic Loop Training 让不同深度都获得监督，可借鉴到多 exit 模型训练：让多个出口都具备较可靠预测能力，便于线上动态早停或按流量负载路由。

  - CLR 恒等残差流与 Shift-Residual Parallel 解码保持循环层间状态传递轻量，工程上可避免循环迭代带来显存和计算大幅增加，适合推理成本敏感的推荐系统。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：Looped Transformer 可以在不增加参数的情况下提高 LLM 有效深度，但已有研究表明循环深度作为 scaling 轴不够可靠：额外循环的收益衰减快，解码延迟却随深度近似线性增长。因此需要一种让每个额外循环都稳定提升精度、同时不过度增加延迟的训练和解码方案。

方法关键点：提出 OmegaLoop。核心是 Cross-Loop Residual（CLR）更新，将标准 pre-norm 残差通过恒等残差流扩展到跨循环，支持跨循环增量细化，同时保持跨循环过渡轻量。配合 Stochastic Loop Training，在每个 batch 内把监督分布到所有 loop depth，鼓励精度随深度单调提升。在此基础上实现 Aggressive Speculative Decoding（ASD）——浅循环作为早期验证器指导后续草稿。为进一步降低延迟，引入 Shift-Residual Parallel（SRP）解码，在 CLR 中加入 Parallel Loop Transformer 的 token-shifting 机制，保持并行效率的同时匹配顺序循环的预测质量。

结果：在总参 4.8B、激活 0.46B 的 MoE 模型上、使用 100B tokens 预训练进行验证，并通过大量消融实验证明各设计选择的有效性。验证 NLL 随循环深度持续下降，同时解码效率大幅优于简单增加 loop depth 的基线。

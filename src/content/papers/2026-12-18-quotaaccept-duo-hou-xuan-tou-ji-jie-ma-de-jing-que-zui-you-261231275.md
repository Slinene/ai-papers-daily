---
title: 'QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate
  Speculative Decoding'
title_zh: QuotaAccept：多候选投机解码的精确最优顺序验证
authors:
- Zhi-Kai Chen
- Mo-Han Ding
- Wen-Hao Guo
- De-Chuan Zhan
- Han-Jia Ye
affiliations:
- School of Artificial Intelligence, Nanjing University, China
- National Key Laboratory for Novel Software Technology, Nanjing University, China
- University of Warwick
arxiv_id: '2612.31275'
url: https://arxiv.org/abs/2612.31275
pdf_url: https://arxiv.org/pdf/2612.31275
published: '2026-12-18'
collected: '2026-12-21'
category: LLM
direction: LLM 推理加速 · 投机解码
tags:
- Speculative Decoding
- Multi-Candidate
- Verification
- LLM Inference
- Sequential Decision
one_liner: 提出 QuotaAccept，通过配额分配实现多候选投机解码中最高接受概率的顺序验证
practical_value: '- 在部署 LLM 做实时推荐/搜索（如对话式推荐、商品问答、搜索解释生成）时，可引入多候选投机解码加速推理，将验证器替换为 QuotaAccept，每轮接受更多
  draft tokens，直接降低延迟、提高吞吐。

  - QuotaAccept 的核心思想「把目标概率视为配额，按顺序分配并预留」可借鉴到需精确控制采样分布的多候选选择/融合场景，例如生成式推荐的 item 候选生成与验证，在保持目标分布前提下优化接受率。

  - 工程实现上，QuotaAccept 仅用一维根求解，计算开销小，适合在线低延迟系统；相比 SpecInfer 等现有方案，实现复杂度低，易于集成到现有 vLLM/TensorRT-LLM
  等推理框架。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

动机：LLM 自回归解码逐 token 生成，推理延迟高。投机解码用小模型起草、大模型并行验证，保持目标分布。多候选投机解码中，draft 模型独立采样一组候选，验证器必须顺序决策每个候选，接受任一个即可继续。联合优化所有候选需要求解多维凸优化，开销大，抵消加速收益。

方法关键点：QuotaAccept 将每个 token 的目标概率视为配额，在多个候选检查之间共享。通过一维根求解，计算每个候选检查时应预留多少配额给后续候选，从而做出顺序接受/拒绝决策。理论证明它在所有保持目标分布的序列验证器中达到最高接受概率。算法简单、计算开销低。

关键结果：在 SpecBench 三个模型对上，每轮接受的 draft token 数比 SpecInfer 增加 6.2%–13.8%，加速效果提升显著。代码开源。

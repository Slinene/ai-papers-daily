---
title: 'PURGE: Extreme MoE Pruning via Joint Reconstruction with Functional Token
  Weighting'
title_zh: PURGE：通过联合重建与功能性 Token 加权的极端 MoE 剪枝
authors:
- Ruslan Berdichevsky
- Oded Ovadia
- Elad Ben-Zaken
- Roei Zigelman
affiliations:
- Dream Group
arxiv_id: '2612.50731'
url: https://arxiv.org/abs/2612.50731
pdf_url: https://arxiv.org/pdf/2612.50731
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: MoE 专家剪枝 · 联合重建与 token 加权
tags:
- MoE
- Expert Pruning
- Reconstruction
- Token Weighting
- Model Compression
- Reasoning Models
one_liner: 无重训练 MoE 专家剪枝方法，用联合重建和推理-答案 token 加权在极端剪枝下显著保持任务性能
practical_value: '- 业务部署 MoE 大模型（如商品文案生成、搜索 query 改写、客服 Agent 推理）时，可直接用 PURGE 做无重训练
  50%–75% 专家剪枝；注意保持每层保留专家数 M≥K，剪枝后直接移除 checkpoint 中专家权重即可降低显存/内存，便于私有化或边缘部署。

  - 校准数据可用业务自己场景的会话/日志：先用未剪枝模型生成或采样真实响应，再按领域切分校准集；论文显示目标域校准能比通用校准更好地保持领域能力，因此可针对电商/搜索语料保留“领域专家”。

  - 对 reasoning/Agent 类输出，把重建 loss 按 token 角色加权很有用：reasoning 与 answer 各占约 49.5%，给
  reasoning-to-answer 转换位置留 1% 权重；可显著减少剪枝后“不停止推理/直接跳过答案”的失败模式，对客服、导购 Agent 尤其关键。

  - 工程实现上，Stage 1 用 Gram 矩阵流式构建二次代理，只额外算每 token 两个 expert，即可捕捉成对删除交互；凸松弛加谱移位求解，单卡可扩展到几百专家。Stage
  2 用 1:50 子采样做贪心 swap，且 Q 可复用于多预算 mask 生成，适合线上迭代出不同资源配额版本。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

动机：稀疏 MoE 扩大参数但部署瓶颈从计算转向内存/带宽，尤其私有化部署和长尾 serving 受限；专家剪枝能缩小 footprint，但极端剪枝下独立打分忽略删除交互、重路由和门归一化，导致精度大幅下降，且推理模型长 CoT 和答案 token 重要性不均。

方法关键点：
- 优化目标：每层选 M 个 routed expert 共享 mask，保留原生 top-K 路由与 gate 归一化，最小化逐 token 输出 L2 重建误差。
- Stage 1：将重构损失改写为每 token Gram 矩阵二次型；利用前 K+2 排名专家可精确评估所有单删/双删损失，流式构造矩阵 Q，匹配最多两专家删除的二次代理；对 Q 加最小非负谱移位 λ 保证凸性，解凸松弛后按最大 m 值删除。
- Stage 2：从 Stage 1 掩码出发，在 1:50 子采样校准 token 上计算所有 M(E-M) 单个 swap 的精确重构误差，贪心应用直到无改善。
- 功能性 token 加权：将校准 token 划分为 reasoning、answer、closing（reasoning-to-answer 转换位置），损失权重为 (1-α)/2 Lthink + (1-α)/2 Lans + α Lclose，默认 α=1%；平衡长短阶段并强调转换位置，防止剪枝后不停止推理或跳过答案。
- 校准：使用未剪枝模型在 RazorCal 会话上自生成最后 assistant turn，教师强制 replay，1,841 会话选择专家，207 会话评估。

关键实验：
- 四个 MoE 模型（Qwen3.8-Flash-Next 512→128，DeepSeek-V4.1-Flash 384→96，Inkling-2-Small 384→96 在 75% 剪枝；GLM-5.3-Flash 288→144 在 50% 剪枝），七项基准（数学、代码、指令跟随、知识）。
- PURGE 在 normalized mean accuracy 上全面优于 REAP、RAZOR、HOPE、OptEP、OMP-MoE；例如 DeepSeek-V4.1-Flash 75% 剪枝下 PURGE 82.7 vs RAZOR 70.0 vs HOPE 58.2；Inkling-2-Small 上 PURGE 79.7 vs RAZOR 25.2。
- Stage 1 alone 已优于所有 baseline；swap refinement 微小提升；功能加权相对 uniform 大幅提升（Qwen 80.8 vs 55.6）。

最值得记住的一句话：MoE 剪枝中，联合重建 + 原生重路由 + 对推理-答案转换 token 的功能性加权，是极端压缩下保持任务能力的关键。

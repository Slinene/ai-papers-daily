---
title: 'Reprise: Adapting Post-Trained Reasoning Language Models for Looping'
title_zh: Reprise：将后训练推理语言模型适配为循环模型
authors:
- Miles Williams
- Rui Li
- Young D. Kwon
- Stylianos I. Venieris
affiliations:
- Samsung AI Center, Cambridge, UK
arxiv_id: '2612.48999'
url: https://arxiv.org/abs/2612.48999
pdf_url: https://arxiv.org/pdf/2612.48999
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: 循环化适配后训练 LLM
tags:
- looped LMs
- distillation
- post-training
- latent reasoning
- test-time compute
one_liner: 用零初始化残差注入与初始策略蒸馏，首次让循环化后训练推理模型稳定超越原模型
practical_value: '- 业务中已有后训练小模型做 Agent 策略、排序解释或广告文案时，不必从 base 重训：用 Loop Residual Injection
  把中间层循环 T=2，W 零初始化可保证起步等价原模型，避免灾难性遗忘。

  - 蒸馏数据可用现网模型离线采样 reasoning traces，再用更大 teacher 做 token-level reverse KL，并在所有 loop
  iteration 平均 loss；这比 on-policy distillation 快约 30 倍，适合低预算快速迭代。

  - 推理时只保留 last-loop KV cache，显存不随循环深度线性增长，准确率几乎不降，可直接降低在线服务成本。

  - 小模型在 1B tokens 级训练即可达到 non-looped 模型 7B tokens 效果，数据效率约 7 倍提升；可先固定 T=1 确认不退化，再开
  T=2 拿增量。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

**动机**

Looping 通过重复执行一组共享层，在不增加参数和显存的前提下扩展计算深度，适合需要逐步推理的任务。但此前方法要么从零预训练循环模型（例如 Ouro 需要超过 7T tokens），要么只适配 base 模型，无法保留后训练推理能力。已有后训练模型适配方法 TaH、TaH2、LoopUS 在生成式推理基准上均明显弱于原始 Qwen3，说明直接替换 post-training 或继续预训练会破坏已有能力。因此需要一个从原模型行为出发、不牺牲原计算深度的循环化方案。

**方法关键点**

- **Loop Residual Injection, LRI**：将模型分为 prelude、looped core、coda。循环输入始终从 prelude 输出 e 出发，后续迭代加入残差：h_{t+1} = e + W RMSNorm(L(h_t) - e)。W 初始化为 0，训练初期模型严格等价于原模型；LoRA 微调后合并，所有循环迭代共享参数。
- **Initial-policy Distillation, IPD**：先从原始模型 q0 采样 response，再用更大的 teacher（如 Qwen3-8B）对每个 token 做 reverse KL，loss 在所有循环迭代上平均。这避免在线采样学生模型，也避免学习 teacher 生成的过难推理轨迹。

**关键实验与结果**

在 AIME 2024/2025、BIG-Bench Hard、CRUXEval-O、GPQA-Diamond、GSM8K-Platinum、IFEval、LeetCode-O、MATH-500、MMLU-Pro 等 10 个基准上，Qwen3-1.7B Reprise T=2 平均 70.20，比原始 65.16 高 5.04 点；比同样训练的 non-looped 模型 66.99 高 3.21 点，说明循环本身贡献显著。T=1 时 66.69，接近 non-looped，说明原计算深度无退化。Qwen3-0.6B 平均提升 10.54 点，MiniCPM5-1B 提升 4.76 点。IPD 优于 SFT、teacher 序列/ logit 蒸馏和 OPD。此外，约 1B tokens 即可达到 non-looped 模型 7B tokens 的最终精度；last-loop KV cache 共享可保持相同显存且精度不降。

**最值得记住的一句话**：零初始化残差注入 + 自轨迹 token-level 蒸馏，是把已后训练小模型循环化的稳定路径。

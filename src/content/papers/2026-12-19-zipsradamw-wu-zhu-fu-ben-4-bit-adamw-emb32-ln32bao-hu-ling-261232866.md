---
title: 'ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division
  Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels'
title_zh: ZipSRAdamW：无主副本4-bit AdamW，Emb32/LN32保护、零除预条件空间随机舍入与单遍融合Triton核
authors:
- Lngel Kyo
affiliations:
- A2O Labs
arxiv_id: '2612.32866'
url: https://arxiv.org/abs/2612.32866
pdf_url: https://arxiv.org/pdf/2612.32866
published: '2026-12-19'
collected: '2026-12-24'
category: Training
direction: 训练优化器 · 4-bit AdamW
tags:
- 4-bit AdamW
- Masterless
- Triton
- Stochastic Rounding
- Memory Efficient Training
- CUDA-ROCm
one_liner: 删除FP32主副本的4-bit AdamW，Blackwell上最快速达14.3x，纯Triton实现且无C++扩展
practical_value: '- 显存优化可复用：推荐/电商场景微调LLM或大模型时，FP32 master weights 每参数4字节是显存大头，借鉴 masterless
  思路可显著降低常驻显存，使3B-7B模型在24GB消费级GPU上全参训练成为可能。

  - Emb32/LN32混合精度策略：对稀疏embedding和1D norm保持FP32，对稠密2D权重做BF16随机舍入，这一做法对推荐系统的大embedding模型有直接参考价值，可在避免精度塌方的同时压缩存储。

  - CPU offload + step-in-backward 工程实现：结合pinned memory和zero-graph-break的chunked cross-entropy，适合在有限资源下微调生成式推荐或Agent模型，值得迁移到现有训练管线。

  - 纯Triton融合kernel避免C++扩展依赖，opt.step提速明显，易于集成；但注意硬件适配差异较大（Blackwell显著、A100有限、ROCm需谨慎），迁移前需做benchmark。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：现有4-bit AdamW虽将优化器状态压缩至1.0-0.51 B/p，但保留FP32 master weights（4.0 B/p），持久显存仍达4.51-5.52 B/p，阻碍消费级GPU上数十亿参数全参训练。ZipSRAdamW 旨在彻底删除FP32主副本，同时保持第二矩元素级精度。

方法关键点：采用 Emb32/LN32 保护——稀疏 embedding 和 1D norm 保留 FP32，对 2D 权重使用无偏 BF16 随机舍入，使持久存储降至 3.10-3.70 B/p。使用零除预条件空间 Dyn4 随机舍入 + L1 缓存 codebook + Philox-7 RNG，实现100k元素零不匹配、零寄存器溢出；dot-segment 2D-only Cautious masking 保护 untied lm_head。支持 step-in-backward 和 pinned CPU offload，配合 chunked cross-entropy 无图断裂。

结果：Blackwell SM120 上 opt.step 比 fused FP32 AdamW 快1.65x-2.68x（124M-3.48B），比 torchao 4-bit 快4.73x-14.3x 至 6.74B（fused AdamW 96GB OOM）。A100 SM80 达到1.43x（1.42B）和1.44x（3.48B）。24GB显存下，3.48B 直接运行（17.80GiB），6.74B 通过 CPU offload + step-in-backward 运行（16.76GiB 分配）。Ablation 分离出 Cautious-2D 的 loss 改善 -0.0732 nat（124M）/ -0.1259 nat（774M）。ROCm RX 7800 XT 上 v0.1.0 因 Wave64 寄存器溢出仅 0.779x/0.825x，后续 v0.1.1+ 优化。

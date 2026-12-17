---
title: 'Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory
  Scaling'
title_zh: Delta-Softmax注意力：键选择性擦除与恒定内存扩展
authors:
- Ping Guo
- Tiantian Zhang
- Rui Zhang
- Xiaotian Song
- Xi Lin
- Mingxuan Yuan
affiliations:
- Hong Kong Metropolitan University
- City University of Hong Kong
- Sichuan University
- Xi'an Jiaotong University
- Hong Kong Research Center, Huawei Technologies Ltd.
arxiv_id: '2612.20844'
url: https://arxiv.org/abs/2612.20844
pdf_url: https://arxiv.org/pdf/2612.20844
published: '2026-12-12'
collected: '2026-12-17'
category: LLM
direction: 长上下文注意力 · 恒定内存擦除
tags:
- Attention
- KV cache
- Long-context
- Erasure
- Hybrid
- Zero-LoRA
one_liner: 在softmax logits中引入可学习的键选择性擦除，使full attention保留无限召回并实现0.0 B/token恒定内存
practical_value: '- **长用户行为序列建模**：电商/推荐场景中，可将用户长期兴趣页和近期行为页视为不同 page，用可学习的 write gate
  保护长期偏好，用阈值余弦触发擦除过时短期行为；Survival-Time RoPE 保证删除后位置连续，实现恒定内存的用户序列建模。

  - **Agent 长期记忆管理**：在电商导购/客服 Agent 中，需要保留用户偏好而丢弃中间草稿。Zero-LoRA 思路极具工程价值：冻结现有 LLM
  主干，只加 0.38% 的轻量擦除模块，通过自我蒸馏 + RLSE 微调，风险低、上线快。

  - **KV cache 弹性部署**：页对齐（B=16）擦除、共享物理 slot 池 + watermark eviction 的工程实现，能把 KV 内存从
  O(T) 降到 O(1)，且一个 checkpoint 适配不同内存池容量，适合线上服务在内存受限时稳定吞吐。

  - **教师注意力监督**：RLSE 中用 full-memory 模型对 page 的注意力作为重要性标签，降低重要 page 的 write gate、提高忽略
  page 的 write gate，这种方法可迁移到推荐/搜索的上下文选择：用教师模型注意力训练轻量选择器。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**  
长上下文推理必须同时保留持久事实的精确召回并物理删除过时状态，但现有方案难以兼顾：append-only attention 内存线性增长，固定尺寸循环有 rank ceiling，衰减注意力会削弱持久事实。需要一个可 erase 的 full attention。

**方法关键点**  
- 在标准 softmax logits 中加入 page 级 log-survival bias ℓ_p(t)≤0，通过 thresholded cosine erasure kernel 累积：当 token query û_τ 与 page key ŵ_p 余弦相似度超过阈值 κ 时，按 β_τ γ_p (ReLU(·)/(1-κ))² 产生擦除量；未超阈值页面零衰减。  
- 写门 γ_p∈[0,1) 保护持久页，erasure rate β_t≥0，阈值 κ 自适应（跟踪 0.99 分位数）。  
- 页对齐 B=16 物理删除：当所有 KV 头 max ℓ < ln ε 时移除页面；Survival-Time RoPE 重索引存活页面保持位置连续；共享固定物理 slot 池 + watermark eviction 实现 0.0B/token。  
- 原生预训练：CE + 协方差白化 + 稀疏预算，soft-to-hard；3:1 Gated DeltaNet 混合。  
- 冻结 backbone 适配：Zero-LoRA 仅加 0.38% 参数，Stage1 自我蒸馏，Stage2 RLSE 校准写门/擦除率，含教师注意力监督。

**关键实验**  
- 合成 MQAR-Overwrite/Scoped Scratchpad 上 8× 外推：Delta-Softmax 保持 100% cold/hot recall，Hard Evict 仅保留 0.6–2.1% pages；FoX hot recall 降至 3.2%，Gated DeltaNet 超 rank 后 <65%。  
- 125M/345M 预训练：匹配 Transformer++ 质量，KV 缓存降至 46.7%/49.2%，混合仅 10.5–11.9%，PPL 优于 Gated DeltaNet。  
- Qwen3.5-9B frozen：0.38% 参数，EvalScope 5 任务均值 80.13% vs full 77.60%；LongBench v2 不限内存 55.47% vs full 53.28%，2048MB 池 54.87%，状态内存 12× 缩小。

**最值得记住的一句话**  
把可学习 key-selective 擦除直接写入 softmax logits，并用页对齐物理删除 + Survival-Time RoPE 把软衰减变成硬删除，让 full attention 在保留 unbounded recall 的同时实现恒定内存。

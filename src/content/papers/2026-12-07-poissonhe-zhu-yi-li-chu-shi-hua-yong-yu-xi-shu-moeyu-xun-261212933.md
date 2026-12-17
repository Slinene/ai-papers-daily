---
title: Poisson-Kernel Attention Initialization for Sparse MoE Pretraining
title_zh: Poisson核注意力初始化用于稀疏MoE预训练
authors:
- Jiang Wu
- Yutong Song
- Hongbo Wang
- Guanghe Cao
- Jeff Lei Liang
affiliations:
- Independent Researcher
- University of California, Irvine
- Google DeepMind
- Oracle
arxiv_id: '2612.12933'
url: https://arxiv.org/abs/2612.12933
pdf_url: https://arxiv.org/pdf/2612.12933
published: '2026-12-07'
collected: '2026-12-17'
category: Training
direction: MoE 预训练 · 注意力初始化
tags:
- Sparse MoE
- Attention Initialization
- Poisson Kernel
- RoPE
- Pretraining
- Optimization
one_liner: 提出基于Poisson核的多尺度注意力初始化，通过RoPE频率分层和输出投影缩放，解决稀疏MoE浅层专家停滞问题
practical_value: '- 在训练基于 Transformer 的推荐/搜索模型（尤其是采用 MoE 或稀疏专家）时，若出现浅层网络梯度消失或专家停滞，可以检查注意力初始化的偏向：标准
  RoPE 初始均匀注意力可能导致深层抢占局部信息，可借鉴 Poisson 初始化按 head 频率分配多尺度窗口，保证各层输入包含足够上下文。

  - 对于 LLM-based Agent 策略模型或多任务推荐模型，其底层共享 Transformer 可能遇到类似浅层信息流问题；采用无需额外超参的初始化方案（仅调整
  query-key bias 和 output projection 缩放）作为训练起点，成本低且可迁移到不同规模。

  - 在生成式推荐（GenRec）或语义ID模型中使用 MoE 时，浅层专家可能只接收单 token，影响学习；可参考该文思路，通过初始化促进注意力多样性，让浅层专家获得序列级信息，避免“专家饿死”。

  - 若现有模型已经预训练，可以尝试对新增的浅层适配模块采用类似的初始化策略，而不必从头预训练，以改善微调时的梯度流。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：稀疏 MoE 在预训练早期，浅层 routed experts 出现停止更新和收缩现象。作者发现，在无偏置 rotary attention 中，纯位置打分从零梯度鞍点开始，深层先逃离并垄断局部上下文，导致浅层注意力层保持空闲，仅向浅层专家传递单 token 输入，使专家缺乏可学习信号。

**方法关键点**：提出基于 Poisson kernel 的多尺度注意力初始化。在标准 RoPE 下，初始化 rotary query-key biases 利用频率层级，将不同 head 设置为从局部到全局的不同 lookback 窗口；同时重新缩放每个 head 的输出投影，使其初始方差匹配均匀注意力。该方法无超参数，不改变模型架构或训练目标。

**关键结果**：在 5B 参数 MoE（512 个 routed experts，每 token 激活 8 个）上，达到标准、local-convolution 和 auxiliary-loss baseline 的 20k 步验证损失，分别只需 39%、26% 和 18% 的 tokens。同时激活所有层的注意力，保持浅层专家持续学习。

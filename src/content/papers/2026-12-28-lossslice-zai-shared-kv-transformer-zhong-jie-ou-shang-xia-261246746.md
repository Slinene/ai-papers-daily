---
title: 'LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers'
title_zh: LossSlice：在 Shared-KV Transformer 中解耦上下文访问与 token 更新
authors:
- Zhiyi Hong
- Shilin Li
- Shoukun Han
- Yuyang Ding
- Mingqing Yuan
- Juntao Li
affiliations:
- School of Computer Science and Technology, Soochow University
- Meta-Stone (Pinghu) Co., Ltd.
arxiv_id: '2612.46746'
url: https://arxiv.org/abs/2612.46746
pdf_url: https://arxiv.org/pdf/2612.46746
published: '2026-12-28'
collected: '2026-12-30'
category: Training
direction: Agent 训练效率优化 · Shared-KV
tags:
- Shared-KV
- Agent Training
- Sparse Supervision
- Training Acceleration
- LoRA
- GRPO
one_liner: 多轮 Agent 训练中仅更新监督位置、通过共享 KV 读取上下文，实现 1.2–1.54 倍训练加速
practical_value: '- 在多轮电商 Agent 的 SFT/RL 训练中，工具返回的商品列表、详情页等长文本通常只有最终操作 token 有监督；可采用
  Shared-KV 架构让上层直接读下层 KV，只更新监督位置，获得约 1.2–1.5x 加速。

  - 对存在局部状态交换的模型（如 DeepSeek 类），不能直接省略非监督位置更新时，可在工具输出后重放一个历史窗口，消除 94% 的预测分歧，作为低成本替代方案。

  - 在线 GRPO 策略更新（如推荐 Agent 策略优化）中，利用稀疏更新减少长 rollout 的反向计算，论文在 GRPO 上加速 1.20x，可直接复用。

  - 长上下文 LoRA 微调可结合该方法，跳过非监督 token 更新以降低显存和时间，适合 32K 上下文的商品详情+多轮会话场景。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：多轮 agent 训练中短动作与长工具输出交替，只有 9–15% 的位置贡献损失，但后续预测依赖完整前文；常规 Transformer 每层更新所有位置造成大量算力浪费。

方法关键点：在 Shared-KV Transformer 中，上层可以读取下层计算的 KV。LossSlice 从监督位置追踪依赖，将剩余工作分布到 GPU。当上层仅通过共享 KV 读取上下文时，只更新监督位置即可保留所有参数梯度；若模型还存在局部状态交换，则通过重放一个窗口降低远距离上下文敏感性的损失。

关键结果：在 Gemma-4-E4B 上，搜索语料三 epoch 微调加速 1.47x、编码语料加速 1.37x；在线 GRPO 策略更新加速 1.20x。在 DeepSeek-V4.1-Flash 上，重放一个窗口消除 94% 因省略局部历史导致的后工具预测分歧，32K LoRA 更新加速 1.54x。结果表明 looped Transformers 可在稀疏监督下通过重复只读层低成本增加深度。

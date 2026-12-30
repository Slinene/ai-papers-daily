---
title: 'LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation'
title_zh: 异步同策略蒸馏中优势新近度决定稳定性
authors:
- Hejian Sang
- Yuanda Xu
- Zhengze Zhou
- Zhichen Zeng
affiliations:
- RadixArk
- Princeton University
- Cornell University
arxiv_id: '2612.42984'
url: https://arxiv.org/abs/2612.42984
pdf_url: https://arxiv.org/pdf/2612.42984
published: '2026-12-25'
collected: '2026-12-30'
category: Training
direction: 异步在线蒸馏稳定性优化
tags:
- Asynchronous On-Policy Distillation
- Reverse-KL
- Advantage Baseline
- KV Cache
- Off-Policy Drift
- Multi-turn Agent
one_liner: 提出保持优势函数基线为最新模型概率而非重建KV cache，可消除异步蒸馏漂移并大幅提速
practical_value: '- 在线蒸馏/RLHF 异步训练中，直接保留旧 rollout 的 KV cache，但在计算 advantage 时用 trainer
  最新 student 模型输出概率作为 baseline，不要重建 KV cache，可避免 straggler 等待且保持稳定。

  - α 混参可作为调节旋钮：α<1 会让学生远离采样策略，导致 off-policy drift 和长度截断；α=1 稳定，α>1 提供向采样策略的 anchor，在思维链数学等任务上可用
  α=0.5~1.25 调优。

  - 对于多轮 Agent 长上下文（64k）训练，live baseline + 保留 KV cache 能实现 6 倍加速且不牺牲精度，适合电商 Agent
  策略迭代时快速训练。

  - 若遇到训练中后期准确率突降、评估截断增多，优先检查 advantage baseline 是否 stale，而非去重建 KV cache。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：异步同策略蒸馏允许 worker 用旧模型 rollout 并异步更新，消除同步等待，但旧 rollout 会破坏 reverse-KL 学习稳定性。常见修复是重建 KV cache，但代价高、效果存疑。

**方法关键点**：将 advantage 中的 student 概率作为控制变量，用 α 混合 stale rollout 基线（α=0）与 live trainer 基线（α=1）。推导出精确梯度分解：α<1 产生排斥项，使学生远离采样策略；α=1 无偏；α>1 增加向采样策略的稳定 anchor。在 60 个数学实验和 64k 上下文的 multi-turn agent 上对比保留 vs 重建 rollout KV cache。

**关键结果**：非 thinking 数学任务上 α=1 使 off-policy drift 下降 569 倍，消除 67–454 次截断；stale baseline 导致延迟振荡和严重长度截断。重建 KV cache 在 α=0 仍崩溃（283 截断），α=0.25 后期突降；α=1 保持与同步训练接近。保留 KV cache 且用 live baseline，数学训练加速 2.19–2.25 倍，64k agent 加速 6.06–6.31 倍，且在 sync gap U=16 时避免 α=0 的准确率崩塌（5.5% → 25%）。

---
title: 'From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA
  Fine-Tuning Drift'
title_zh: LoRA微调漂移的后修复：从权重空间手术到对比协方差过滤
authors:
- Soheyl Massoudi
- Nathan Corecco
- Grégory Duthé
- Mark Fuge
affiliations:
- ETH Zurich
arxiv_id: '2612.31817'
url: https://arxiv.org/abs/2612.31817
pdf_url: https://arxiv.org/pdf/2612.31817
published: '2026-12-18'
collected: '2026-12-23'
category: Training
direction: LoRA微调漂移的后修复
tags:
- LoRA
- Catastrophic Forgetting
- Weight-Space Editing
- Contrastive Covariance Filtering
- Safety Alignment
- Post-Hoc Model Editing
one_liner: 提出对比协方差过滤CCF，用单次前向激活协方差构造闭式滤波器，修复LoRA微调后的通用/安全漂移，无需重训
practical_value: '- 在电商/广告文案生成、搜索词改写等 LoRA 微调场景中，常出现基座通用推理与指令跟随退化；可借鉴 CCF 思路：用 domain
  和 general 两份数据的单次前向激活做协方差差，构造低秩滤波器，几分钟内后处理 LoRA 权重，不用重训或回滚。

  - 相比 WiSE-FT 权重插值，CCF 是闭式解且无需多组权重搜索，能同时保持任务精度并大幅降低通用文本 KL drift（CAD 上最高 17.9× 更低），适合作为快速上线时的安全兜底层。

  - 如果推荐/Agent 系统依赖 base LLM 的规划、工具调用和指令遵循能力，LoRA 针对下游任务微调后可用 CCF 恢复安全对齐（HEx-PHI 从
  46.7% 恢复到 95.3%），降低合规风险。

  - 注意论文验证域是 CAD、数学和安全，不是电商推荐数据集；建议在自有 domain 上先快速实验 covariance filter 是否影响推荐指标，但实现成本很低，值得尝试。'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
LoRA 微调虽然参数少，但 1 个 epoch 的 SFT 也可能导致 catastrophic forgetting，显著损害通用推理、指令遵循和安全对齐。已有的权重空间编程 agent 能基于内部激活做梯度自由权重编辑修复小 bug，但不清楚是否能扩展到数十亿参数 LLM，或产生可复用算法。

### 方法关键点
先在 4B–27B LLM 的程序化 CAD 生成任务上评估自主权重编辑 agent：梯度自由权重编辑无法从零引导出新技能，但能有效修复微调漂移，最多降低 94% 通用文本 KL drift 且保持任务精度。审计发现独立 agent 运行收敛到同一闭式算子，将其形式化为 Contrastive Covariance Filtering (CCF)。CCF 利用单次前向传播得到的 domain 和 general 激活协方差，计算闭式滤波器，保留领域行为、抑制通用漂移，无需重训，单 GPU 分钟级完成。

### 关键结果
在三个域×三种子的评估中：CAD 域 4B–27B，Math 域 Llama-3.2-1B，Safety 域 Qwen3.5-4B。相比 WiSE-FT，CCF 在更高 CAD 精度下实现最高 17.9× 更低 KL，math 上 WikiText-2 遗忘减少 93%；安全对齐 HEx-PHI 从 46.7% 恢复到 95.3%，整体优于 Safe LoRA 和训练时子空间基线。

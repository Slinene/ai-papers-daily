---
title: In-Context Learning as a Rehearsal of Recovery for Depth Pruning
title_zh: 将上下文学习作为深度剪枝恢复的预演
authors:
- Geewook Kim
- Sangdoo Yun
affiliations:
- NAVER CLOUD AI
- NAVER AI Lab
arxiv_id: '2612.29360'
url: https://arxiv.org/abs/2612.29360
pdf_url: https://arxiv.org/pdf/2612.29360
published: '2026-12-17'
collected: '2026-12-18'
category: Training
direction: LLM 深度剪枝 · In-Context Learning
tags:
- Depth Pruning
- In-Context Learning
- Model Compression
- Layer Pruning
- LLM
- Vision-Language Model
one_liner: 用上下文学习能力受损作为探针预测深度剪枝后修复质量，低成本选出更优剪枝层集
practical_value: '- 线上部署 LLM 到推理端（如 query 理解、推荐解释、Agent 决策）需深度剪枝压缩时，可用 ICL 探针快速筛选要剪掉的层：只需少量前向，无需微调每个候选，比只看剪枝后
  loss 更贴近修复后的实际表现。

  - 剪枝层集合的选择比剪枝标准重要：固定预算下，选哪几层比选择哪种剪枝 score 公式对最终修复质量影响更大。业务上应优先确定层集，再调剪枝准则，避免在次要因素上耗费算力。

  - 多模态模型（如商品图文理解、视觉 LLM）剪枝时，不要只剪语言塔，需显式分配两个塔的移除预算：不同分配决定模型保留的是视觉理解还是文本推理能力，需按业务侧重点测试。

  - 该方法可低成本对多个剪枝配置排序，适合在模型压缩流水线中作为预筛步骤，把有限微调预算留给少数有希望的候选层集。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：深度剪枝移除整个 transformer block 后需要微调修复。现有选择标准基于移除前损伤，无法判断修复能否恢复；候选组合爆炸（从 36 层中移除 9 层有 9400 万种），实际依赖启发式（如剪连续后期层）。

**方法关键点**：
- 将 in-context learning 视为隐式权重更新，用移除后模型上下文学习能力受损程度作为恢复后质量的预测探针。
- 对每个候选移除层集打分，分数结合 ICL 能力下降与现有损伤分数，只需少量前向 pass，无需微调每个候选。
- 带 demonstrations 时探针信号更强，符合 ICL 观点。

**关键结果**：
- 五个语言模型、超过 1600 次剪枝修复运行：ICL 探针比单纯 present-damage 分数更好预测修复后质量，带 demonstrations 提升更明显。
- 固定预算下，被移除层集合的变化对修复后质量影响远大于已发布剪枝准则之间的选择；没有单一位置在所有骨干模型上都安全。
- 25% 移除比例下，本方法在两种修复目标下五模型平均最佳，超过短暂微调每个候选的基线，且流水线成本仅其几个百分点。
- 扩展至视觉语言模型：发现两个塔之间预算分割决定哪些能力存活，而非像先前工作只剪语言塔。

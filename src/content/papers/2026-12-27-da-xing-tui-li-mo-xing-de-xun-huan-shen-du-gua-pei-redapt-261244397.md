---
title: 'ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models'
title_zh: 大型推理模型的循环深度适配 ReDAPT
authors:
- Yecheng Wu
- Song Han
- Han Cai
affiliations:
- Massachusetts Institute of Technology
- NVIDIA
arxiv_id: '2612.44397'
url: https://arxiv.org/abs/2612.44397
pdf_url: https://arxiv.org/pdf/2612.44397
published: '2026-12-27'
collected: '2026-12-29'
category: Training
direction: 循环深度适配 · 大模型推理增强
tags:
- Looped Transformers
- Reasoning LLM
- On-policy Distillation
- SFT
- Model Adaptation
one_liner: 提出两阶段流程ReDAPT，将后训练非循环Transformer转为三遍循环模型，数学与代码平均提升13.4/19.3个百分点
practical_value: '- 业务中使用开源LLM做复杂query改写、商品属性抽取或Agent工具规划时，可对中间层共享并重复3次，在不增加参数存储的条件下提升推理深度；配合SFT+on-policy蒸馏有望改善多步推理准确率，适合资源受限的落地场景。

  - 多轮工具调用场景可借鉴OPD阶段：让模型先产出自身轨迹，用更强模型或环境反馈筛选高质量样本进行蒸馏，可提高Agent在工具选择和参数填充上的稳定性。

  - 对于已完成SFT的线上LLM，可采用ReDAPT思路做低成本升级：只增加中间层重复pass，而不重新预训练或扩大模型，便于快速A/B验证。

  - 循环带来的推理开销需重点评估：可通过不同pass间共享KV cache、对不同难度样本动态设置pass次数来平衡延迟，在实时搜索/推荐生成链路中尤其重要。'
score: 7
source: huggingface-daily
depth: abstract
---

## 动机
循环Transformer通过重复共享层为每个token增加计算，已有工作多从头训练或仅适配基座模型。但业务中大量存在已后训练的非循环推理模型，如何低成本将其转换为循环模型并保持/提升推理性能，是一个实际问题。

## 方法关键点
提出两阶段流程ReDAPT：
- **监督微调（SFT）**：先让模型适应循环结构，在中间层做三次 pass。
- **On-policy蒸馏（OPD）**：利用模型自身响应结合反馈训练，使模型更有效利用新增深度。

应用于Qwen3、OLMo 3、Ministral 3共六个模型，规模从1.7B dense到30B MoE。

## 关键结果
- 六模型平均：竞赛数学提升 **13.4 个百分点**，代码生成提升 **19.3 个百分点**。
- 四个Qwen3模型在多轮工具使用上提升 **17.1 个百分点**。
- 相同训练recipe下，循环模型在三个领域均优于非循环对照。
- 分析发现：SFT教会模型使用循环深度；循环使OPD收益偏向更难的数学题；同一OPD更新在后续pass中提升准确率更高。

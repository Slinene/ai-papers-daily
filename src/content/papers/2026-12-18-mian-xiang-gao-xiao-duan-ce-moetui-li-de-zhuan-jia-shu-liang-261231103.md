---
title: Joint Runtime Optimization of Expert Count and Precision for Efficient On-Device
  MoE Inference
title_zh: 面向高效端侧MoE推理的专家数量与精度联合运行时优化
authors:
- Changjo Lee
- Suhwan Kim
- Myeonggyun Han
affiliations:
- Kyungpook National University
arxiv_id: '2612.31103'
url: https://arxiv.org/abs/2612.31103
pdf_url: https://arxiv.org/pdf/2612.31103
published: '2026-12-18'
collected: '2026-12-21'
category: LLM
direction: 端侧 MoE 推理优化 · 动态精度与专家数
tags:
- MoE
- On-Device Inference
- Quantization
- Expert Skipping
- Runtime Optimization
one_liner: 在共享平均比特预算下，联合优化每 token 每层 MoE 的专家数量与每专家精度，显著加速端侧解码
practical_value: '- 在资源受限的端侧或边缘设备上部署大模型时，可借鉴「联合优化计算图的两个维度（专家数、精度）」的思路：不固定激活专家数或统一量化位宽，而是根据输入
  token 动态分配，在相同平均比特预算下获得更高精度或更低延迟。

  - 校准感知误差预测（calibration-aware error prediction）无需实际执行候选专家即可评估配置质量，可迁移到推荐系统中对不同用户/请求动态选择模型分支或特征精度的场景，降低在线决策开销。

  - 相位感知敏感度估计（phase-aware sensitivity estimation）区分 prefill 和 decode 阶段分配比特，对生成式推荐或对话式
  Agent 的流式解码有参考价值：decode 阶段对延迟更敏感，可降低精度，prefill 阶段可保留更高精度。

  - 在线预算控制（online budget control）将全局比特预算动态分配到不同 token 和层，类似推荐系统中对流量分层分配计算资源，有助于在满足延迟
  SLO 的前提下最大化整体收益。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**  
MoE 模型容量大但内存占用高，端侧部署需 offload 专家权重，存储 I/O 成为主要瓶颈，即使有缓存和预取。现有方法通过 expert skipping 和混合精度量化降低权重需求，但未在运行时探索专家数量与精度之间的输入相关权衡。

**方法关键点**  
提出端侧 MoE 推理系统，在共享平均比特预算下，对每个 token 和每个 MoE 层联合优化专家数量与每专家精度。核心组件：
- 校准感知误差预测：不执行专家即可评估候选配置的误差，避免昂贵的前向计算。
- 相位感知敏感度估计：区分 prefill 和 decode 阶段的不同敏感度，动态分配比特。
- 在线预算控制：跨 token 和层自适应分配比特，满足整体平均比特约束。

**关键结果数字**  
在 Jetson Orin Nano 和 Google Pixel 11 上测试 Qwen3-30B-A3B：
- 相比均匀 4-bit 量化，解码加速 2.45–4.15×，每 token 解码能耗降低 49.9–73.8%。
- 相比 BF16，平均准确率损失仅 1.31–3.02 个百分点。
- 与固定专家数的动态精度分配相比，匹配比特预算下四个基准的平均准确率提高 2.52–5.20 个百分点。
- 相比 MoE-APEX，平均解码加速 2.25×，生成基准准确率仅降低 1.44 个百分点。

---
title: 'Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained
  MoE'
title_zh: Nested-MoE：从单个预训练 MoE 学习多内存预算模型家族
authors:
- Chongjun Tu
- Wei Cheng
- Peng Ye
- Yicheng Rong
- Gang Yu
- Difan Zou
- Tao Chen
affiliations:
- Fudan University
- StepFun
- CUHK
- Shanghai Innovation Institute
arxiv_id: '2612.37744'
url: https://arxiv.org/abs/2612.37744
pdf_url: https://arxiv.org/pdf/2612.37744
published: '2026-12-21'
collected: '2026-12-23'
category: Training
direction: MoE 多内存预算压缩与蒸馏
tags:
- MoE
- model compression
- distillation
- expert pruning
- memory budget
- LLM serving
one_liner: 从一个预训练 MoE 导出嵌套的完整专家子模型家族，省 73% 存储且半容量保留 97% 精度
practical_value: '- 电商/广告/搜索场景常需在 T4/A10/H20 等不同显存卡上部署 LLM Agent 或生成式推荐模型，Nested-MoE
  的“单 checkpoint 导出多档完整专家子模型”能减少多份权重存储与运维成本；16K 样本快速恢复，适合业务化迭代。

  - verifier-protected joint distillation 的梯度阻断机制可借鉴：当小模型验证通过时屏蔽大模型在重叠专家上的直接梯度，避免大模型更新破坏小模型的正确分布；该思路可用于多档位联合蒸馏、多场景推荐模型
  co-training 时的梯度冲突控制。

  - 第一阶段 expert reorder 强调跨专家交互、层输入刷新与 ending-position retention，保护推理闭合；对带 CoT/工具调用的推荐
  Agent 压缩有直接参考，不要只按静态重要性剪专家，要结合位置与推理链路。

  - 子模型保留 intact experts 而非 width slicing，可直接在 vLLM/SGLang 等主流 MoE 推理框架上加载，工程落地成本低。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：MoE 每 token 仅激活少数专家，但内存仍须保留所有路由专家，固定 checkpoint 无法适配多种内存预算；分别训练、宽度裁剪超网、一次性剪枝、常规联合蒸馏各有缺陷。

**方法**：Nested-MoE 分两阶段。第一阶段 recalibrated backward expert ordering，基于 signed cross-expert interactions、refreshed layer inputs 与 ending-position retention 移除完整专家，保持推理闭合。第二阶段 verifier-protected joint distillation，让成对子模型共享离线教师响应训练；小模型验证通过时，阻断大模型在重叠路由专家上的直接权重梯度。

**结果**：在七个多模态 MoE 骨干（Qwen、GLM、DeepSeek）与九个基准上，平均准确率超过静态专家剪枝基线，恢复后超过宽度切片超网 10–36 点，六个模型超过 Sandwich KD。半容量下 Qwen3.5-35B-A3B 保留 97.1% 教师精度，节省 45.9% BF16 权重内存；DeepSeek-V4.1-Flash 保留 98.4%，节省 134.5 GiB（28.8%）内存。

---
title: 'No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference'
title_zh: 无需引擎支持：将任意 PyTorch 模型转为快速 LLM 推理
authors:
- Ting Sun
- Yixuan Qiu
- Yanru Li
- Quzhe Huang
- Miaolei Zhang
- Guangrong He
- Xupeng Miao
- ChonLam Lao
affiliations:
- Wizard Intelligence Learning Lab
- Shanghai University of Finance and Economics
- Peking University
- Tsinghua University
arxiv_id: '2612.18018'
url: https://arxiv.org/abs/2612.18018
pdf_url: https://arxiv.org/pdf/2612.18018
published: '2026-12-10'
collected: '2026-12-17'
category: Other
direction: LLM 推理编译优化
tags:
- LLM Inference
- Compiler
- vLLM
- SGLang
- Model-agnostic
one_liner: InferGen 编译器自动把训练前向转成增量推理并 lowering 到 vLLM/SGLang 等，无需模型特定实现
practical_value: '- 团队自研或微调自定义 LLM 架构（如电商搜索中的 Semantic ID 生成、商品文案改写模型）时，常因推理引擎不支持而无法享受
  PagedAttention、continuous batching 等优化；可借鉴 InferGen 的模型无关编译思路，自动生成增量推理实现，省去手写 vLLM/SGLang
  适配，快速上线实验。

  - 多模型、多后端部署时，用同一份编译计划自动 lowering 到 vLLM、SGLang、Transformers 或 native runtime，避免为不同引擎维护不同实现，降低工程维护成本。

  - 对于低延迟查询改写、搜索词生成等在线场景，如果使用了较新或混合架构模型而原生引擎支持滞后，可参考其“分析算子依赖、将训练前向转为增量执行”的方法，生成带 KV
  cache 管理的推理代码，获得接近甚至超过原生引擎的吞吐。

  - 注意：该工作本身不直接提升推荐/搜索效果，但能加速生成式推荐模型的迭代和部署，适合作为基础设施层的效率工具。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：高效推理是 LLM 开发与部署的关键，但现有推理引擎依赖模型特定实现，无法跟上快速演化的模型架构。很多模型即使有定义和权重，也缺少高效推理支持。

**方法关键点**：InferGen 是一个模型无关的 ad hoc 推理编译器与运行时。它通过分析算子语义与依赖，自动将训练前向计算转换为增量执行，推导状态管理语义，并 lowering 到 vLLM、SGLang、HuggingFace Transformers 以及独立 native runtime。整个过程无需修改原始模型实现。

**关键结果**：在 9 个不同模型上，InferGen 均能在 30 秒内生成高效推理实现。对于无原生引擎支持的模型，相比 compiled full-prefix execution，吞吐最高提升 789.1 倍。对于 vLLM 已支持的模型，几何平均达到原生 vLLM 吞吐的 1.00 倍；同一编译计划可迁移到 SGLang 和 Transformers，在 Qwen3-8B 上差距在 1% 以内，在混合 LFM2-2.6B 上达到原生 SGLang 吞吐的 1.09–1.18 倍。

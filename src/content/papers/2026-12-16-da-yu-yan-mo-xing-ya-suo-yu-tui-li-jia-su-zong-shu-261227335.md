---
title: 'Model Compression and Inference Acceleration for Large Language Models: A
  Survey'
title_zh: 大语言模型压缩与推理加速综述
authors:
- Weizhong Huang
- Yuexiao Ma
- Xiawu Zheng
- Liujuan Cao
- Rongrong Ji
arxiv_id: '2612.27335'
url: https://arxiv.org/abs/2612.27335
pdf_url: https://arxiv.org/pdf/2612.27335
published: '2026-12-16'
collected: '2026-12-18'
category: LLM
direction: LLM高效推理与压缩部署
tags:
- Model Compression
- Inference Acceleration
- LLM Serving
- KV Cache
- Speculative Decoding
- Quantization
one_liner: 统一部署视角综述LLM压缩与加速，提出延迟内存框架、能力保护策略及组合交互矩阵
practical_value: '- 对话式推荐 Agent 需要低延迟，可优先考虑 speculative decoding 与 KV cache 优化，不必升级硬件。

  - 长用户行为序列或商品描述 prompt 可做 token 压缩（如 prompt compression）降低首 token 延迟，但需注意长程召回衰减，对关键用户特征保留敏感
  token。

  - 量化压缩对多步推理（如商品筛选、价格比较）影响较大，应采用敏感层保护或非均匀 bit 分配，避免端到端指标看似稳定但推理链质量下降。

  - 组合方法需参照交互矩阵：例如量化与投机解码可叠加加速，但剪枝与量化可能复合误差，需验证对推荐排序/生成文案质量的影响。'
score: 7
source: arxiv-stat.ML
depth: abstract
---

**动机**：LLM 规模增长，多模态与长推理链使权重存储、KV cache 和顺序解码成本急剧上升，但现有综述多将模型压缩与推理加速分开讨论，缺乏选择依据、能力保护与组合指导。

**方法关键点**：从统一部署视角提出请求级延迟与内存框架，覆盖九类方法——量化、剪枝、蒸馏、低秩分解、高效架构、prompt/视觉 token 压缩、KV cache 优化、投机解码、自适应计算。通过文本与多模态基准，分析架构、批大小、上下文长度、模态如何转移瓶颈并影响端到端增益。进一步解释为何平均指标稳定但多步推理、长程召回、视觉感知会急剧下降，总结保护手段：敏感单元保护、六层非均匀预算分配、误差修复、精确验证与细粒度测试。此外，构建跨方法交互矩阵，标明组合何时可放大加速或恢复精度，何时收益递减、误差复合或系统冲突。

**关键结果**：无单一量化数字，但系统梳理了各方法在文本与多模态场景下的效果与限制，强调端到端效率必须结合服务系统与能力退化风险综合评估。

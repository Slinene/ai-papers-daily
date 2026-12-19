---
title: 'SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning
  over Videos'
title_zh: SceneCompiler：面向视频空间推理的按需3D场景编译
authors:
- Yiming Zhang
- Yixiang Hu
- Peijun Dong
- Shaofeng Zhang
- Yuan Liu
- Hongjie Zhang
- Xue Yang
- Zhihang Zhong
affiliations:
- Shanghai Jiao Tong University
- Cornell University
- University of Science and Technology of China
- The Hong Kong University of Science and Technology
- Shanghai Artificial Intelligence Laboratory
arxiv_id: '2612.26210'
url: https://arxiv.org/abs/2612.26210
pdf_url: https://arxiv.org/pdf/2612.26210
published: '2026-12-16'
collected: '2026-12-19'
category: Multimodal
direction: 视频空间推理 · 3D 场景编译
tags:
- Spatial Reasoning
- VLM
- Token Efficiency
- 3D Scene
- Training-free
one_liner: 训练无关框架按需编译简化3D场景，以1/3推理成本实现更高视频空间问答精度
practical_value: '- **按需信息选择**：参考“只编译问题需要的场景”，在推荐/搜索中可按 query 或用户意图选择少量关键商品/特征帧，避免全量多模态编码，降低推理成本。

  - **结构化中间表示**：将多模态证据（视频帧）编译为可执行 3D 场景再渲染给 VLM，类比把商品图文、用户行为编译为结构化场景图或知识表示，再输入 LLM
  做推理，可能提升关系型问题回答。

  - **视角选择/信息最大化**：选择最能暴露答案的视角渲染，可借鉴到商品展示选择最有信息量图像或生成解释时突出关键属性。

  - **训练无关插件式**：无需微调即可叠加多种 VLM，可作为低成本试验方案，快速验证“场景编译”思路。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：视频空间推理的证据分散在不同时间戳和视角，直接处理整个视频 token 消耗大，但大量帧增加的新空间信息有限。

**方法关键点**：
- 训练无关框架，给定问题后先选择少量包含相关物体及其周围环境的帧；
- 将选中帧编译成简化且可执行的 3D 场景；
- 从能暴露问题所问空间关系的视角渲染该场景；
- 将渲染结果交给 VLM 回答，避免逐帧处理原始视频。

**关键结果数字**：
- 在 ReVSI 和 MMSI-Video-Bench 上，基于 GPT、Gemini、Qwen 三种 backbone；
- 准确率高于直接视频 QA；
- 端到端推理成本约为直接视频 QA 的 1/3；
- 与最强训练无关方法相比，准确率相当或更高，但成本显著更低。

示例 ReVSI 案例 5728 中，直接视频 QA 消耗 89,514 tokens 预测错误，SceneCompiler 仅 25,985 tokens 并预测正确。

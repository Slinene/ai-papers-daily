---
title: 'OmniSyntax: Code as a Unified Multimodal Representation for Agents'
title_zh: OmniSyntax：以代码作为统一多模态表示供智能体感知与融合
authors:
- Yuanhao Ban
- Hengguang Zhou
- Jiaqi Feng
- Xiaohuan Pei
- Justin Cui
- Cho-Jui Hsieh
affiliations:
- University of California, Los Angeles
- Tsinghua University
arxiv_id: '2612.15424'
url: https://arxiv.org/abs/2612.15424
pdf_url: https://arxiv.org/pdf/2612.15424
published: '2026-12-08'
collected: '2026-12-24'
category: Multimodal
direction: 多模态 Agent · 代码即表示
tags:
- Multimodal
- Code Representation
- Training-free
- Agent
- Cross-modal Fusion
one_liner: 提出训练无关框架，将图像/视频/音频/3D/机器人场景表示为可执行代码，让无多模态编码器的 LLM 实现跨模态推理与融合
practical_value: '- 在电商多模态商品理解中，可让 coding agent 把商品图、短视频、属性表、3D 展示等统一写成可执行程序（如 render
  函数、属性字典），避免为每个模态单独训 encoder，直接用纯文本 LLM 做推理。

  - 借鉴 reconstructor 环：让 LLM 生成代码描述图片/视频/音频后，实际运行代码验证重建质量（例如像素相似度、数值一致性），形成无需标注的自监督闭环，适合商品多模态数据质量评估。

  - 跨模态融合中，图像+表格、图像+3D、图像+机器人状态用统一代码表示后，LLM 排序/问答有明显提升（论文分别 +3.0 / +4.0 / +16.7 点），可迁移到商品图+销量表、商品
  3D 模型+用户行为序列等异构特征融合。

  - 对于没有原生音频/视频输入能力的 LLM，可先由 reconstructor 把音频转成代码（如波形参数、事件列表），再交给 solver 推理，低成本扩展推荐
  Agent 的模态覆盖。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：
多模态模型通常依赖专用编码器和成对对齐训练，新增一个模态就要新 encoder、新数据和一轮训练，且多模态之间可能互相干扰，限制模型扩展。

方法关键点：
OmniSyntax 是训练无关框架，把图像、视频、音频、3D 扫描和机器人场景统一表示为可执行程序。两个代理协作：reconstructor（编码代理）不断编写并修改程序来重建输入，通过运行程序验证重建质量，无需访问原始数据；solver（推理代理）读取多个模态的程序，一起回答问题或控制机器人。同时提出 OmniRead 评测集，覆盖五种多模态任务，测试代理编写和解释代码的能力。

关键结果数字：
在无模态编码器情况下实现感知，GPT-6-Astra 本身不能接收音频，但在 video-audio QA 子任务上达到 62% 准确率，接近原生多模态模型 Gemini 4 Argon 的 64%。跨模态融合上，GPT-6-Astra 使用 OmniSyntax 后，在 image-table、image-3D、image-robot-state 融合上分别提升 3.0、4.0、16.7 个点，证明可执行代码能作为统一、可检查的多模态感知与融合介质。

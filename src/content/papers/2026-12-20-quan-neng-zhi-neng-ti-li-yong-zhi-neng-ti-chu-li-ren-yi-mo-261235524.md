---
title: 'Omni-Agent: Harnessing Agents for Any Modality'
title_zh: 全能智能体：利用智能体处理任意模态
authors:
- Hao Fei
- Mingyang Hao
- Tianjie Ju
- Bobo Li
- Shengqiong Wu
affiliations:
- University of Oxford
- National University of Singapore
arxiv_id: '2612.35524'
url: https://arxiv.org/abs/2612.35524
pdf_url: https://arxiv.org/pdf/2612.35524
published: '2026-12-20'
collected: '2026-12-25'
category: Multimodal
direction: 多模态 Agent · 任意模态感知
tags:
- Agent
- Omni-modal
- Perception
- LLM
- Open-source
- Evaluation
one_liner: 开源 Omni-Agent 让任意 LLM 无需训练处理任意模态，通过 Sense 层字节级感知与 Mind 层多轨迹推理，平均提升 8.8
  点
practical_value: '- **解耦感知与推理层**：可借鉴 Sense 层对 11 种数据形式做字节级解码与由粗到细读取，在电商商品多模态数据（图片、视频、音频、3D
  模型）中构建统一感知适配层，让 LLM 无需训练即可抽取结构化属性。

  - **模态开放、数据形式封闭**：电商中商品数据类型多样但格式有限，可将常见数据形式抽象为统一接口，用工具调用扩展 LLM 的感知能力，避免为每个新模态训练专用模型。

  - **多轨迹推理与分歧重测**：Mind 层独立多轨迹求解并在分歧时重新测量文件，可用于商品属性抽取、短视频内容理解、质检图像分析等任务中提高答案准确性，尤其是处理模糊或低质量多模态内容时交叉验证。

  - **开源组件可直接集成**：Omni-Agent 已开源，可直接嵌入现有 Agent 工作流处理非标准模态数据，如用户上传的音频评论、包装扫描、传感器日志等，快速构建多模态数据解析能力。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有原生多模态大模型仅覆盖 126 种模态中的 15 种，编码类 Agent 虽能打开任意文件但常误读内容，无法可靠地感知和推理任意模态数据。

**方法**：Omni-Agent 是一个开源 Agent harness，让任意 LLM 无需训练即可处理任意模态。其核心观察是：模态构成开放集合，而承载数据的形式是封闭的。系统分两层：Sense 层针对 11 种数据形式（如 FLAC、DICOM、SEGY、点云等）附加感知算子，在字节级验证文件解码方式，并由粗到细读取内容；Mind 层对每个问题沿多条独立轨迹求解，当轨迹间答案不一致时，触发对文件内容的重新测量以校准。

**结果**：在 10 个 backbone（3 个 GPT 模型和 7 个 9B–552B 开源模型）上评估，相比仅使用工具的 Agent，Omni-Agent 在困难任务上的感知准确率平均提高 10.1 个百分点，总体答案准确率平均提高 8.8 个百分点，所有 backbone 均有提升。其中 GPT-6.2-sol 感知准确率达到 98.1%，在困难任务上比 Claude Code with Claude Opus 5 高出 12.5 个百分点。

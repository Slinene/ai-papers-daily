---
title: Demystifying Thinking With Images
title_zh: 揭示“以图思考”机制：分辨率差距填补策略
authors:
- Bingyang Wang
- Xinyan Velocity Yu
- Yunjie Tian
- Haozheng Luo
- Di Fu
- Nuno Vasconcelos
- Yijiang Li
affiliations:
- Georgia Institute of Technology
- University of Southern California
- Independent Researcher
- Northwestern University
- University of California, San Diego
arxiv_id: '2612.12272'
url: https://arxiv.org/abs/2612.12272
pdf_url: https://arxiv.org/pdf/2612.12272
published: '2026-12-07'
collected: '2026-12-22'
category: Multimodal
direction: 多模态推理 · 视觉注意力机制分析
tags:
- thinking with images
- multimodal reasoning
- grounding
- resolution gap
- SFT
- RL
one_liner: 系统消融发现TWI并非通用推理支架，而是模型学习的分辨率差距填补策略
practical_value: '- 在多模态商品/广告图像推理Agent中，不要盲目要求模型进行visual grounding/crop；先判断输入分辨率是否足以回答，若足够直接回答，可显著减少推理开销。

  - 对于需要细节的任务（如识别小字标签、缺陷细节），优先通过提升输入分辨率或局部放大来填补分辨率差距，而非训练复杂grounding策略；增益主要来自分辨率提升，而非裁剪内容本身。

  - 若微调多模态模型希望提高grounding能力，必须在grounding后提供正确的裁剪反馈（crop feedback），否则高分辨率任务上的优势会受损；数据构造时需确保grounding后紧跟对应裁剪图。

  - 当前模型经常在已答对的问题上仍执行grounding，可用RL或SFT训练模型仅在输入缺乏细节时才触发grounding，从而减少不必要操作且几乎不损失精度，节省算力。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：Thinking With Images (TWI)——定位区域、通过裁剪视图聚焦、并在后续推理中引用该视图——已成为多模态智能的标准组件，SFT和RL均能提升性能，但其机制未被理解。

**方法关键点**：在Thyme SFT、DeepEyes、Chain-of-Focus三个代表性框架上，对13个基准和受控分辨率的图像集，系统消融TWI各组件在测试时、SFT期间和RL期间的影响；同时检查HART的降分辨率RL配方。

**关键结果**：
- 通用基准上训练模型平均而言不依赖TWI，高分辨率图像仅grounding即可保留大部分增益，不依赖焦点内容。
- 给定定位所需最低输入分辨率后，TWI增益随输入图像与焦点步骤最大可提供像素之间的分辨率差距增大而增大。
- 训练时正确的裁剪反馈是提高grounding能力并保持高分辨率基准上TWI优势的必要条件。
- 当前模型不管需不需要都使用grounding，多数grounding发生在已答对的问题上。
- 受控训练实验显示，训练模型仅在输入缺乏细节时使用grounding，可减少grounding且几乎不损失精度。

结论：TWI不是通用推理支架，而是学习到的分辨率差距填补策略。

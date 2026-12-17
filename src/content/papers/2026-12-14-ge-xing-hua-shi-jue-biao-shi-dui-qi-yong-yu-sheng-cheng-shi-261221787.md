---
title: Personalized Visual Representation Alignment for Generative Multimodal Recommendation
title_zh: 个性化视觉表示对齐用于生成式多模态推荐
authors:
- Seonwoo Choi
- Kibum Kim
- Chanyoung Park
- Donghyun Kim
affiliations:
- Korea University
- KAIST
arxiv_id: '2612.21787'
url: https://arxiv.org/abs/2612.21787
pdf_url: https://arxiv.org/pdf/2612.21787
published: '2026-12-14'
collected: '2026-12-17'
category: GenRec
direction: 生成式推荐 · 视觉-文本对齐
tags:
- VLM
- Multimodal Recommendation
- Contrastive Learning
- Personalization
- Generative Recommendation
- Visual Alignment
one_liner: 提出 PerVRA，用双重对比学习对齐个性化视觉与文本表示，提升 VLM 推荐中的视觉信息利用
practical_value: '- 电商多模态推荐中不要直接微调 CLIP 等通用视觉 encoder，而是冻结它，加一个轻量 MLP 投影层，用用户历史商品图像做对比学习来学习个性化视觉表征，既避免破坏预训练特征，又降低训练成本。

  - 借鉴 dual contrastive 设计：把用户历史交互商品同时作为正样本（聚合偏好）和难负样本（避免重复推荐），在召回或排序模型中可平衡“偏好一致性”和“推荐新颖性”，尤其适合猜你喜欢、搭配推荐等场景。

  - 引入 repetition penalty loss 来抑制模型预测历史已购商品，可以用于 LLM 生成式推荐或商品文案生成中，防止重复推荐、增加多样性。

  - PMA 思路是在 LLM 后期层用个性化视觉特征引导文本表示，对多模态商品描述生成、图片选品等任务有直接参考价值，且训练时模块可在推理时丢弃，不增加线上耗时。'
score: 8
source: arxiv-cs.MM
depth: full_pdf
---

## 动机
现有 VLM 推荐系统直接使用 CLIP 等 vision encoder 提取视觉特征，但这些特征面向通用视觉感知，难以捕捉用户的个性化偏好（如喜欢的风格、颜色、类别）。同时，VLM 在 LLM 后期层往往过度依赖文本 token，视觉信息被严重削弱，导致 Multimodal 变体相比 Text-only 提升有限。

## 方法关键点
- 基于 UniMP 框架，提出 **PerVRA**，包含两个模块：**PVRL**（个性化视觉表示学习）和 **PMA**（个性化多模态对齐）。
- **PVRL**：通过用户历史交互商品图像，用对比学习 refine 视觉特征，使同一用户历史商品在嵌入空间更接近，捕捉用户偏好。
- **PMA**：用增强后的视觉特征引导 LLM 中的文本表示，显式对齐视觉和文本，提升视觉信号在最终推荐中的贡献。
- 设计 **dual personalized contrastive learning**：
  - **UCL**：历史商品作为正样本，鼓励用户历史内一致性。
  - **RCL**：历史商品作为难负样本，增强目标商品与历史商品的判别性。
- 额外引入 **repetition penalty loss**，抑制模型重复推荐历史交互商品。
- 所有辅助模块只在训练时使用，推理零额外开销。

## 关键实验
- 数据集：Amazon（Baby/Beauty/Clothing/Grocery/Sports/Toys）、H&M、Netflix、Book-Crossing。
- 对比基线：UniMP、MQL4GRec、MMM4Rec、VIP5+ 等。
- Amazon 序列推荐 HR@5 从 0.069 提升到 0.080，NDCG@5 从 0.042 提升到 0.051；H&M 上 HR@5 从 0.077 提升到 0.087。
- 多模态搜索 HR@5 从 0.185 提升到 0.246，选择任务 F1 从 0.727 提升到 0.803。
- 视觉干预实验显示 PerVRA 对正确图像依赖更强，同类目错图下 HR@5 下降 0.034（UniMP 仅下降 0.001），说明真正利用了细粒度视觉特征。
- 训练时间仅增加约 9%。

## 最值得记住的一句话
让用户历史商品在对比学习中同时扮演正样本（聚合偏好）和难负样本（避免重复），在个性化视觉空间里兼顾偏好一致性和推荐判别性，且不增加推理成本。

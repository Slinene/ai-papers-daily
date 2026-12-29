---
title: Gradient-Guided Fine-Tuning
title_zh: 梯度引导微调：用激活对齐学习推理
authors:
- Dushyant Singh Chauhan
- Nils Lukas
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence
arxiv_id: '2612.44613'
url: https://arxiv.org/abs/2612.44613
pdf_url: https://arxiv.org/pdf/2612.44613
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM 推理微调 · 激活对齐
tags:
- activation alignment
- fine-tuning
- reasoning
- KL regularization
- LLM
one_liner: 提出梯度引导微调 GFT，用参考答案激活方向对齐替代全序列 token 模仿，提升推理泛化
practical_value: '- 在电商/搜索的 LLM 微调中可借鉴：如果存在大量多路径正确回答（如查询改写、推荐解释、Agent 规划），不要只用逐 token
  CE 模仿参考答案，可尝试用参考答案的梯度方向作为激活对齐目标，保留学生模型自身生成路径，提升泛化。

  - 激活对齐损失可加在所有 decoder 层并用归一化权重，无需挑选特定层；工程实现上能降低调参成本，适合快速迁移到不同规模的 LLM。

  - 引入 KL 正则约束学生生成上下文 vs 参考上下文，可防止训练后期生成退化/重复；在业务模型微调（生成式推荐、对话式搜索）时尤其重要，可保留多样性。

  - 注意：该方法目前只在数学推理验证，迁移到电商/Agent 场景前建议先做小规模离线评测，重点检验是否比 SFT 更容易保持输出多样性且不损失准确率。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：SFT 逐 token 模仿参考解答，无法区分推理路径与最终答案，容易过拟合措辞，限制模型自身推理泛化。GFT 旨在利用参考解答激活方向，而非直接优化全响应交叉熵。

**方法**：先生成学生响应，将参考和学生推理输入同一模型回放；用参考答案负对数似然的梯度识别答案敏感方向；采用方向性激活对齐目标更新参数，避免全响应 CE；跨所有 decoder 层加归一化权重做激活对齐，无需选层；引入 KL 正则约束学生生成上下文，缓解训练后期生成塌缩。

**结果**：在 GSM8K、MATH Intermediate Algebra、MATH Precalculus 三个数学推理基准，Qwen3-0.6B/1.7B/4B 上，最佳 GFT 配置比 SFT 高 GSM8K +0.8–3.6 pp，两个 MATH 子集 +7–33 pp。

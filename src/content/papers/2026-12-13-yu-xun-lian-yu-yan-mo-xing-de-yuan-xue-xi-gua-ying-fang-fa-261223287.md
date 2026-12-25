---
title: Meta-Learning Adaptations for Pretrained Language Models
title_zh: 预训练语言模型的元学习适应方法
authors:
- Mohammed Mazin
- Mishal Muneer
affiliations:
- TheWariend
arxiv_id: '2612.23287'
url: https://arxiv.org/abs/2612.23287
pdf_url: https://arxiv.org/pdf/2612.23287
published: '2026-12-13'
collected: '2026-12-25'
category: Training
direction: 元学习驱动的少样本适应
tags:
- meta-learning
- few-shot
- adaptation
- frozen-LM
- ridge-regression
- parameter-efficient
one_liner: 用小型元学习网络预测冻结语言模型单层更新，少样本分类优于提示但弱于线性分类器
practical_value: '- 少样本新品类/意图分类（如电商新类目、广告新行业标签）可考虑冻结 LLM + 小网络生成单层更新 + ridge 合并，避免在
  prompt 里携带全部示例，降低在线长 prompt 成本和隐私风险。

  - 但强烈建议先做线性 probe（LLM 隐藏层特征 + 线性分类器）作为基线：论文中它精度更高（77.8% vs 74.9%），实现简单、训练快。

  - 注意任务特异性：元学习得到的默认更新强度不能跨任务通用，上线前需按任务校准/验证，否则可能出现私有任务中两个时间段负向的情况；可引入任务难度或样本量控制更新幅度。

  - 如果业务已有 LoRA/Adapter，可借鉴“预测更新”思路：用一个小元网络为每个任务生成适配参数初始化，再用少量样本微调，可能比固定强度更稳。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：少样本分类任务中，常见做法有 prompting、缓存 prompt、线性分类器、权重更新，但如何在部署时不携带示例并保持性能？论文探索用元学习生成权重更新。

方法：训练 Experience Updater（7.9M 参数），针对每个标注样本预测冻结语言模型某一层输出的变化；再用 ridge regression 把所有样本预测合并为单个任务更新矩阵。元学习阶段在其他任务上反馈更新后模型在新样本上的分类表现，学习如何预测有效更新。部署时只需任务指令、候选答案和新输入，无需读取示例。

结果：53 个公开任务、每任务 32 样本，更新后准确率 74.9%，比 prompting 高 4.7 个百分点（95% CI 0.8–8.7），与同层 LoRA 接近；但同一层特征上训练线性分类器可达 77.8%，且对标签噪声更敏感。私有费用分类任务上默认更新在两个时间段降低准确率，提示单一更新强度有风险。

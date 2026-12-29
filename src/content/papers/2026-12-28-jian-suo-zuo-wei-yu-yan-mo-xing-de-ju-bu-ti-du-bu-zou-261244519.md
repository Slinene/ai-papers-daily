---
title: Retrieval as a Local Gradient Step for Language Models
title_zh: 检索作为语言模型的局部梯度步骤
authors:
- Jiaxin Bai
- Hongjun Xu
- Jiaxuan Xiong
- Haoyu Huang
- Yisen Gao
- Yufei Li
- Zhongwei Xie
- Hong Ting Tsang
- Boyi Zhang
- Qiao Xiao
affiliations:
- Hong Kong Baptist University
- The Hong Kong University of Science and Technology
- The Hong Kong University of Science and Technology (Guangzhou)
- University of Edinburgh
arxiv_id: '2612.44519'
url: https://arxiv.org/abs/2612.44519
pdf_url: https://arxiv.org/pdf/2612.44519
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: LLM 持续学习 · 检索与梯度混合
tags:
- Retrieval-Augmented
- Continual Learning
- Gradient Memory
- Forgetting Mitigation
- Mixture of Strategies
- Language Models
one_liner: 提出梯度记忆与混合检索策略MoRS，在无遗忘下获得持续预训练95%增益
practical_value: '- 电商新品冷启动或热点内容更新时，可利用「梯度记忆」思想：为新物品构建基于相似物品/上下文检索到的梯度缓存，推理时注入中间层，避免全局微调导致旧品类推荐效果遗忘。

  - 混合冻结模型、检索与梯度记忆的在线融合策略（MoRS）可迁移到推荐/广告模型：在输出层或中间层加可微门控，用 teacher-forced loss 学习动态权重，比单一检索增强或全量
  CPT 更稳，工程上易实现。

  - 局部 lookup 比全局梯度更新在相同遗忘预算下收益高 3–5 倍，提示模型更新时应优先做基于相似样本的局部更新（如 LoRA 子集选择、动态路由），降低遗忘风险。

  - 面对全新领域数据（如新广告素材、新闻热点），可先构建外部 datastore + 梯度记忆层，快速获得大部分增益（约 95%）而不重新训练，显著提升迭代效率。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM 知识截止后，持续预训练（CPT）能学习新文本但会遗忘无关领域，检索保持权重不变却对 datastore 未覆盖文本效果受损。利用线性层单步梯度与训练 token 键值查找的对偶性，发现局部查找在相同遗忘水平下比全局梯度步骤多获得 3–5× 收益。

**方法关键点**：提出 **gradient memory**，将每个 token 最近邻居存储的 loss 梯度加到中间层；提出 **Mixture of Retrieval Strategies (MoRS)**，在线混合冻结模型输出、检索段落和梯度记忆，用 teacher-forced loss 保证每 token 偏差不超过基模型 0.021 nats。

**关键结果**：在 2026 新闻数据上，该数据与 datastore 无 13-gram 重叠，MoRS 获得 CPT 增益的 95%，且未观察到遗忘现象；局部查找策略在相同遗忘预算下显著优于全局梯度更新。

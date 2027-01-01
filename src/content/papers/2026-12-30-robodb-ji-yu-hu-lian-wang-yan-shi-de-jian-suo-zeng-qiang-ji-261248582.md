---
title: 'RoboDB: Retrieval-Augmented Robot In-Context Learning from Internet Demonstrations'
title_zh: RoboDB：基于互联网演示的检索增强机器人上下文学习
authors:
- Wenqi Jiang
- Qi Wen
affiliations:
- National University of Singapore
arxiv_id: '2612.48582'
url: https://arxiv.org/abs/2612.48582
pdf_url: https://arxiv.org/pdf/2612.48582
published: '2026-12-30'
collected: '2027-01-01'
category: RAG
direction: 检索增强的Agent上下文学习
tags:
- Retrieval-Augmented Generation
- Robot Learning
- In-Context Learning
- Embodied AI
- Demonstration Database
one_liner: 构建RoboDB索引11K+机器人数据集，机器人执行时检索互联网经验，将任务成功率从47%提升至67%
practical_value: '- 可借鉴「跨域经验库 + 检索增强」架构：在电商/客服Agent中，构建历史成功案例库（如高转化对话、优质推荐解释），执行时用当前用户query+上下文特征检索并筛选相关案例，作为few-shot注入LLM上下文，提升复杂场景决策质量。

  - 检索后增加「有用性筛选」环节：RoboDB的RUA会从检索到的跨机器人演示中筛选适用于当前场景的片段，再推理迁移。推荐/广告Agent也可在检索后加一道轻量LLM筛选器，过滤与当前用户或物品不匹配的历史经验，而非直接把top-k全部塞入context。

  - 使用「任务指令+场景视觉特征」多模态查询：电商搜索推荐中可类比用「用户意图+当前页面/商品视觉截图」联合检索历史行为或案例，提高检索精度，尤其适合多模态LLM场景。

  - 工程上，RoboDB对互联网规模数据做清洗与索引，强调数据质量和可检索性。内部构建案例库或体验库时，先定义统一schema与清洗流程，再建立向量+关键词混合索引，可支撑实时检索。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：前沿多模态大模型可直接控制真实机器人，但在复杂、长程或接触密集的任务上，仅靠指令不够，通常需要在同一机器人同一场景预先采集演示作为上下文学习样例，成本高且泛化差。论文探索用互联网规模机器人经验替代同机演示，提出Robot RAG。

**方法关键点**：
- 构建RoboDB，清洗并索引Hugging Face上超过11K个数据集的机器人episodes。
- 执行时，机器人使用代理（RUA）以任务指令+场景照片作为查询，检索跨机器人演示。
- RUA对检索结果进行有用性筛选，只保留适合当前场景的episodes。
- 筛选后RUA推理这些经验如何迁移到当前场景，再输出动作。

**关键结果**：在SO-101机械臂多个真实任务上，检索互联网演示使任务成功率从47%提升到67%，平均进度分从70提升到84。

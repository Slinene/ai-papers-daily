---
title: 'The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text
  and Visual Data for Pretraining and Mid-training'
title_zh: 多模态智能数据基础：预训练与中段训练文本视觉数据构建
authors:
- Di Yin
- Junru Lu
- Xinyi Dai
- Lingfeng Qiao
- Yunjia Xi
- Qinglong Zhang
- Yun Liu
- Zhijun Chen
affiliations:
- Tencent
- Independent Researcher
arxiv_id: '2612.39124'
url: https://arxiv.org/abs/2612.39124
pdf_url: https://arxiv.org/pdf/2612.39124
published: '2026-12-22'
collected: '2027-01-02'
category: Training
direction: 多模态预训练数据构建综述
tags:
- data curation
- pretraining
- multimodal
- text data
- vision data
- survey
one_liner: 系统综述多模态预训练与中段训练中文本和视觉数据的构建流程与关键决策
practical_value: '- 电商搜索/推荐场景中，商品详情页、用户行为轨迹、会话日志等原始数据可转化为不同监督形式：如将点击序列转为文本序列时，需注意时间因果与
  session 边界，避免未来信息泄露。

  - 视觉-文本数据构建思路可迁移到商品图文匹配：对商品图与标题/描述进行清洗与对齐，利用 caption 生成、空间标注（如关键区域框）提升多模态召回与排序。

  - Agent 轨迹 / 搜索结果数据用于训练时，要区分“上下文暴露”与“预测目标”：用户已浏览的搜索结果不必作为 label，可仅作为 context，降低噪声并提升模型对真实决策信号的拟合。

  - 构建训练集时，需按 query/item/用户粒度检查与线上评估集重叠，避免数据泄漏；对合成数据需验证是否增加独立证据，避免重复常见模式。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：训练语料即使来源相同，其加工方式会赋予不同的监督信号，例如表格转文字可能丢失单位、搜索结果为 agent 上下文不等于预测目标；多模态预训练与中段训练中的数据构建决策直接影响模型能力。

方法关键点：系统综述文本与视觉数据构建。文本部分覆盖通用网页、专业文档、书籍、代码、合成语料，以及多语言对齐、长上下文样例、交互轨迹；视觉部分追踪交错文档与视频的收集，以及 caption、空间标注、多图任务的派生过程。对每个类别区分“源材料复用”与“方法复用”，重建常见处理流程，并对比各数据集的目标与验证过程。

关键结果：澄清了语料统计无法回答的问题——合成文本是否提供独立证据、评估数据是否被排除、哪些材料可再分发、模型对各模态的实际暴露程度。虽然为综述无实验数字，但通过结构化对比为数据构建提供了可操作的决策框架。

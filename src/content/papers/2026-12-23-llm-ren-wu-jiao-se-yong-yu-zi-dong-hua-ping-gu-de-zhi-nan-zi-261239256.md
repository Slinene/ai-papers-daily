---
title: 'Guidelines for Using LLM-Based Personas in Automated Evaluation: Lessons from
  27 Human-Centered Datasets'
title_zh: LLM 人物角色用于自动化评估的指南：来自 27 个人本数据集的教训
authors:
- Mingyuan Zhong
- James Fogarty
- Jacob O. Wobbrock
affiliations:
- University of Washington
arxiv_id: '2612.39256'
url: https://arxiv.org/abs/2612.39256
pdf_url: https://arxiv.org/pdf/2612.39256
published: '2026-12-23'
collected: '2026-12-28'
category: Eval
direction: LLM Persona 自动化评估
tags:
- LLM personas
- automated evaluation
- user simulation
- design guidelines
- false positives
one_liner: 从 27 个数据集总结 LLM persona 评估的 11 条设计指南，明确 persona 使用时机、历史利用与群体估计策略
practical_value: '- 在电商/推荐场景用 LLM persona 做自动化评估时，若目标是评分预测，优先把用户历史 rating 纳入 prompt；但若目标是排序质量，不必投入精力做历史匹配，因为对
  item ranking 无显著帮助。

  - 多个 persona 对同一请求重复生成回答没有额外预测价值，工程上应避免重复调用，单次 persona prompt 即可，节省推理成本与延迟。

  - persona 可能引入 false positives，自动化评估的产出不能直接作为线上缺陷清单，需设置阈值或人工复核，尤其当涉及不同用户群体（如特殊需求）时。

  - 估计群体意见分布时，不要简单依赖多个不同 persona 的采样平均，应参考论文的 11 条指南设计更合理的聚合方法，例如基于历史数据调整权重。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

针对 LLM persona 在自动化评估任务中的有效性缺乏系统研究的问题，论文调研并分析了 27 个开放数据集，围绕三个核心问题展开：何时使用 persona 提示、如何利用个人历史、如何估计群体意见分布。方法上通过对比实验，考察 persona 对预测准确率、排序对齐、假阳性率等指标的影响。关键发现：persona 能帮助检测用户特定问题，但会增加 false positives；个人 rating history 可提高预测 accuracy，但无助于 item ranking 对齐；对同一问题使用多个不同 persona 进行多次提示，相比单次提示几乎没有额外预测价值。最终综合为 11 条设计指南，涵盖任务类型选择、历史信息使用方式、群体分布估计策略等。尽管实验聚焦于结构化任务，其结果揭示了可迁移到更复杂 persona 应用的策略与风险。

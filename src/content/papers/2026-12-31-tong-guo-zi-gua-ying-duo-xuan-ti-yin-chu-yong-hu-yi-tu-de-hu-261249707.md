---
title: Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive
  Recommendation
title_zh: 通过自适应多选题引出用户意图的交互式推荐
authors:
- Jujia Zhao
- Ruihao Yu
- Xin Xin
- Zhumin Chen
- Suzan Verberne
- Zhaochun Ren
affiliations:
- Leiden University
- Shandong University
arxiv_id: '2612.49707'
url: https://arxiv.org/abs/2612.49707
pdf_url: https://arxiv.org/pdf/2612.49707
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 交互式推荐 · 主动意图引出
tags:
- Interactive Recommendation
- User Intent Elicitation
- Multiple-Choice Questions
- Value of Information
- Bayesian Latent Intent
one_liner: 提出 ChoiceRec，以多选题呈现高层意图假设，让用户选择而非自由表述，并用价值信息决定何时提问
practical_value: '- 对话式推荐/导购 Agent 中，将澄清问题设计成多选题而非自由文本：用户只需识别偏好，认知负担更低；系统也能预计算每个选项对推荐结果的预期影响。

  - 用 Value of Information 控制提问时机：当信息增益不足以覆盖交互成本时不问，适合电商 push、购物助手等高频场景，降低打扰。

  - 维护 Bayesian latent intent memory，并基于推荐边界和不确定性生成选项；结合 Laplace posterior update
  融合选择反馈，可用于会话内用户意图建模与冷启动。

  - 让选项来自影响 top-N 决策的候选意图：只问能改变当前推荐排序的问题，避免无效交互，可借鉴到精排/重排阶段的交互澄清。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

## 动机
交互式推荐系统需要主动澄清用户当前需求，但自由形式交互存在两个问题：系统难以预测用户回复会如何更新对用户偏好的信念；用户需要回忆、组织并表达尚未清晰成形的偏好，认知负担高。

## 方法关键点
ChoiceRec 将澄清问题设计成显式的多选题：
- 维护 Bayesian latent intent memory 对用户意图进行概率建模；
- 从推荐边界和记忆不确定性中构造决策敏感选项，每个选项对应一个高层意图假设；
- 用户只需选择最符合当前目标的选项，而不是从零表述；
- 系统在提问前利用 value of information 评估提问价值，决定是否以及何时提问；
- 用户选择通过 Laplace posterior update 更新意图记忆，影响后续推荐。

## 关键结果
在三个公开数据集上，ChoiceRec 在排序性能和交互效率上均一致优于 SOTA baseline。

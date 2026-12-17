---
title: Sampling a Language Model by Perturbing Its Weights
title_zh: 通过扰动权重对语言模型进行采样
authors:
- Akshat Gupta
- Alexander Lu
- Janice May Lin
- Marquita Ellis
- Leshem Choshen
- Gopala Anumanchipalli
- Chun-Liang Li
affiliations:
- UC Berkeley
- IBM Research
- Weizmann Institute of Science
- Google
arxiv_id: '2612.27227'
url: https://arxiv.org/abs/2612.27227
pdf_url: https://arxiv.org/pdf/2612.27227
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: 权重空间采样 · 测试时间缩放
tags:
- weight-space sampling
- test-time scaling
- Gaussian perturbation
- normalization layers
- LLM inference
one_liner: 提出权重空间采样，扰动模型权重取 top-1 预测，可替代 token 空间采样并实现测试时间缩放
practical_value: '- 在生成式推荐/文案生成中，需要多样候选（query 改写、广告标题、推送文案）时，可固定解码策略为 greedy，仅对被选中的
  normalization 层权重加高斯扰动，以极低参数开销（<0.01%）获得与温度采样相当的多样性，便于工程实现与 A/B 测试。

  - 权重扰动幅度直接对应生成多样性/随机性，可作为新的可调超参，替代或配合 temperature、top-p，实现更平滑的多样性控制，且解耦于 token 级采样逻辑。

  - 该方法可视为从邻近模型分布中采样多个“模型”，生成候选后再用 reranker 或 reward model 筛选，适合 test-time scaling
  类架构：在电商搜索/推荐中做多路召回、多候选生成后重排。

  - 注意：主要适用于需要多样生成但不想改解码策略的场景；业务上可先在 LN 层扰动上做低成本验证。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

## 动机
传统 LLM 采样固定权重，在 token 空间从输出分布采样。随着 test-time scaling 流行，需要大量多样候选，但 token 采样逻辑和温度调参对推理工程有一定约束。本文提出权重空间采样：通过扰动模型权重，把采样从“选 token”变成“选邻近模型”。

## 方法关键点
- 对原始模型权重加各向同性高斯扰动，每次采样得到一个邻近模型，取 top-1 预测。
- 定义 top-1 distribution：多个邻近模型 top-1 token 的频率分布，发现它能匹配原始模型在某个温度下的 token 分布。
- 扰动幅度越大，对应匹配温度越高，因此可直接用扰动幅度控制随机性。
- 在 code 和 math 基准上做 test-time scaling，权重空间采样达到与 token 空间采样相似的准确率。
- 仅扰动归一化层（占参数量 <0.01%）即可恢复扰动全模型的大部分变异，参数高效。

## 结果
- top-1 distribution 与原始 token 分布在某些温度下接近。
- 权重空间采样与 token 空间采样在 code/math 基准上 solve 的问题重叠度高，准确率相似。
- 只扰动 LN 层（<0.01% 参数）保留大部分多样性。

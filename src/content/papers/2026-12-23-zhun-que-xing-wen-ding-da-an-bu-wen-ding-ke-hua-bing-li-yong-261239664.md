---
title: 'Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer
  (In)stability'
title_zh: 准确性稳定，答案不稳定：刻画并利用 LLM 答案（不）稳定性
authors:
- Leon Swazinna
- Elisabeth Kirsten
- Bruno Demattos Nogueira
- Asja Fischer
- Muhammad Bilal Zafar
affiliations:
- Ruhr University Bochum
- Research Center for Trustworthy AI
arxiv_id: '2612.39664'
url: https://arxiv.org/abs/2612.39664
pdf_url: https://arxiv.org/pdf/2612.39664
published: '2026-12-23'
collected: '2026-12-24'
category: Eval
direction: LLM 评估 · 答案稳定性与自适应采样
tags:
- LLM evaluation
- answer stability
- stochastic decoding
- self-consistency
- adaptive sampling
- uncertainty estimation
one_liner: 发现 LLM 在采样解码下准确率虽稳定但答案不一致比例大幅上升，并提出预测不稳定性的选择性自一致性策略
practical_value: '- 在生产环境中若使用温度大于 0 的采样解码，应监测答案稳定性而非仅看准确率；尤其对困难 query，建议记录多次采样的答案分布，识别不稳定
  prompt。

  - 可以基于预生成特征（如输入长度、模型输出熵、logits 方差等）训练轻量分类器预测 prompt 的不稳定性，无需标注即可部署；对高不稳定预测的 prompt
  采用多次采样自一致性或贪婪解码，稳定 prompt 单次采样，可节省约 27% 推理时间。

  - 对需要一致性的场景（如商品推荐理由生成、客服问答），直接使用低温度或确定性解码；若必须采样，对预测不稳定的 query 触发重试或人工审核。

  - 评估 LLM 系统时，报告多次采样的稳定性指标（如不一致比例、答案方差），避免单次准确率掩盖模型在边缘 prompt 上的随机行为。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM 通常用单一准确率评估，但在非贪婪解码下，即使固定 prompt 和配置，模型也可能给出不同答案。这种不稳定性在部署中造成困扰，而基准测试忽略了它。

**方法关键点**：在六个模型、五个基准上，对温度 0 到 1 和不同 top-p 网格采样重复生成，定义答案不一致比例衡量稳定性。分析不稳定性与准确率、温度、推理轨迹的关系。进一步利用预生成特征（无需 ground-truth 标注）训练预测器，识别未来的不稳定 prompt，并基于预测实现选择性自一致性策略。

**关键结果**：温度从 0 升到 1 时，准确率几乎不变，但不一致 prompt 比例平均增加 48 个百分点；不稳定性集中在低准确率 prompt，跨温度持续，与早期 token 分歧和关键分支决策相关；选择性自一致性达到与现有自适应采样相当的准确率，同时减少平均 27% 的墙钟时间。

---
title: The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer
title_zh: 向 RAG 模型透露其闭卷答案的隐性代价
authors:
- Talal Ashraf Butt
- Muhammad Iqbal
affiliations:
- Higher Colleges of Technology
arxiv_id: '2612.39682'
url: https://arxiv.org/abs/2612.39682
pdf_url: https://arxiv.org/pdf/2612.39682
published: '2026-12-23'
collected: '2026-12-24'
category: RAG
direction: RAG 防污染防御评估
tags:
- RAG
- Poisoned Passages
- Defence
- Evaluation
- Closed-Book Answer
- LLM
one_liner: 揭示注入模型闭卷答案的防御虽能挽救已知问题但会损害未知问题准确率，评估必须区分问题已知与否
practical_value: '- 在电商 RAG 客服或商品问答中，若用「模型闭卷答案」作为防污染信号，必须按 query 是否属于模型已知分桶评估；平均指标会掩盖对长尾/未知问题的损害，监控也应分桶。

  - 部署前可在目标模型上测量 corruption break-even 率作为防御开关阈值，且该阈值不可跨模型复用；不要用固定阈值或从其他模型迁移。

  - 对 prompt 中披露模型自身答案的防御，建议只对高置信已知 query 启用；对未知问题应依赖检索到的可信段落而非模型先验，避免自证错误拉偏。

  - 评估 RAG 鲁棒性时，采用多次闭卷采样（如 3 次）区分模型已知/未知问题，作为标准评估切分，能更真实反映防污染收益与代价。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：RAG 容易被 poisoned passages 操纵，近期防御通过在 prompt 中声明模型闭卷答案来抵抗。但该答案只在模型已知问题上有效；在未知问题上它是模型自己的错误，会拉偏模型离开正确段落。现有防御评估没有按模型是否知道问题切分，平均指标稀释了损失。

方法关键点：通过三次 closed-book 采样将每个问题分类为 known 或 unknown；在 10 个 1B–70B open-weight 模型上测试最小形式防御；分别在全部 passage poisoned 和全部 passage correct 条件下评估，并测量 corruption break-even 率，检验其跨问题集、跨模型预测能力。

关键结果：全 poisoned 时，防御提升 known 问题 accuracy 最高 0.43（9 个模型）；全 correct 时，损害 unknown 问题 accuracy 最高 0.16（7 个模型），Bonferroni 校正后 4 个模型损失仍显著；整体平均损失仅 0.02–0.11。两个模型上 stated answer 比 label naming source 影响更大。目标模型自身测量的 corruption break-even 率在 177 例中预测 161 例，跨模型则不比固定阈值更好。因此防御是否划算取决于部署模型、未知问题占比和语料中毒程度，评估应分别报告已知与未知问题准确率。

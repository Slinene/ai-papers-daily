---
title: Training Thermodynamic Language Models for Code by Semantic Mutational Learning
title_zh: 通过语义突变学习训练代码热力学语言模型
authors:
- Sai T. Reddy
- Evangelos Stamkopoulos
- Théo Schifferli
- Thomas Bikias
affiliations:
- Department of Biosystems Science and Engineering, ETH Zurich, Basel, Switzerland
- Botnar Institute of Immune Engineering (BIIE), Basel, Switzerland
arxiv_id: '2612.29391'
url: https://arxiv.org/abs/2612.29391
pdf_url: https://arxiv.org/pdf/2612.29391
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: LLM 判别训练 · 语义突变学习
tags:
- Thermodynamic Language Model
- Semantic Mutational Learning
- Code Generation
- Verifier
- LLM
- Deep Mutational Scanning
one_liner: codeTLM 用语义突变学习训练轻量二体判别头，将冻结 LLM 代码 pass/fail 准确率提至 65.2%，首解率从 20% 升至 56.2%
practical_value: '- 冻结生成大模型，外挂轻量判别头（Global Pair Head + Per-Test Head + Cross-Attention
  Decoder）做二体特异性打分，可迁移到生成式推荐/query 生成：用点击/转化/通过等业务正负样本训练 verifier，对候选 item 或 query
  进行低成本实时重排序，避免上线大模型精排。

  - 语义突变学习：对每个候选样本做单 token 级和组合突变，构造海量对比变体（pass/fail 或高/低质量），类似 DMS，为判别模型提供更强的对比信号，可借鉴用于文案/query
  改写效果的预判和样本增强。

  - 推理极快（0.019 GPU-s/program），可将判别头作为粗筛器，剪枝 43% 的昂贵 LLM-judge 或人工评估调用；在电商场景可先用它过滤低质量生成候选，再送精排或实验。

  - 模型能预测单 token 编辑存活（AUROC 0.896）和多 token 编辑效果（0.806），可复用于广告/推送文案的修改效果预估，减少线上 A/B
  实验成本。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

**动机**：代码 LLM 学习单序列语法分布，token likelihood 无法区分规范满足程序与流畅幻觉，类似蛋白质语言模型不能预测抗原结合。软注意力 attention 有玻尔兹曼分布形式，序列负对数似然是自由能，这定义了计算热力学，从而可以用热力学语言模型（TLM）捕获双体语义特异性。

**方法关键点**：codeTLM 冻结 Qwen2.5-Coder-7B 作为单体能量景观生成器，训练 40.2M 参数（6.3M Global Pair Head 对称 InfoNCE、6.3M Per-Test Head、27.6M Cross-Attention Decoder）。语义突变学习把 program-problem 的 pass/fail 映射为抗体-抗原结合/不结合，负选择采用同问题失败程序，深度突变扫描做 token 级编辑。数据包含 11,065 个 Python 问题、1.24M 候选程序、78.2M 单 token DMS 变体和 12.9M 组合变体，使用 cluster-disjoint 划分。

**关键结果**：held-out 问题上 pass-vs-fail 准确率从 56.8%（frozen cosine）和 50.3%（LLM 1-body log-likelihood ratio）提升到 65.2%，超过 CLIP-/CLM-/JEPA-/EBT-like 目标。无执行时 first-call solving 从 20.0% 提升到 56.2%，top-5% enrichment 24 倍，剪枝 43% 的 LLM-judge 调用；预测单 token 编辑存活 AUROC 0.896、多 token 0.806、broken tests 0.773。在 6,222 问题上训练的 decoder 生成 95.1% 非复制解，verified hits/GPU-s 是 Qwen-7B 的 8.9 倍，且无饱和，预测 $5×10^4$ GPU-hours 可达前沿代码性能。

---
title: 'Spinning Straw into Gold: Small Amounts of Synthetic Derivations Improve Reasoning
  in Instruction-Tuned Models'
title_zh: 点石成金：少量合成推导提升指令微调模型推理能力
authors:
- Filipe Laitenberger
- Dawid Jan Kopiczko
- Patrick Haller
- Yuki M Asano
- Alan Akbik
affiliations:
- Humboldt-Universität zu Berlin
- Fundamental AI Lab, University of Technology Nuremberg
arxiv_id: '2612.04365'
url: https://arxiv.org/abs/2612.04365
pdf_url: https://arxiv.org/pdf/2612.04365
published: '2026-12-17'
collected: '2026-12-22'
category: Training
direction: 合成演绎数据增强推理训练
tags:
- synthetic data
- deduction
- instruction tuning
- reasoning
- program-generated data
- LLM
one_liner: 用短程序生成构造上正确的多跳演绎数据，仅替换1-5%指令微调样本，大幅提升推理且不伤通用能力
practical_value: '- 低成本构建“正确 by construction”的推理训练数据：用短程序生成结构化多跳演绎题/解，混入电商场景的规则推理、优惠叠加、客服策略、Agent
  多步规划等 SFT 数据，1% 比例即可见效，不需要人工标注或教师模型蒸馏。

  - 优先用程序生成的过程轨迹替代模型自写的 CoT：论文证明同量模型生成推理样例增益不足五分之一；业务中若要提升多跳/规则推理，应加入可验证的 procedural
  trace，而非仅筛选大模型输出。

  - 小比例替换策略可避免通用能力退化：5-40% 替换下通用基准基本不变，说明可以安全地增强特定推理能力，不影响推荐/搜索主任务。

  - 该数据不含世界知识，适用于组合推理和规则演绎，不能替代事实知识；若用于带实体的电商查询，需叠加 RAG/知识库，将逻辑推理与商品/规则事实分离。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：合成指令数据通常由另一个语言模型生成，难以保证正确性且依赖教师模型。论文反其道，用短程序生成多跳演绎问题与解答，构造上正确且无世界知识。

**方法关键点**：将程序生成的 derivation 文档替换指令微调混合的 1-40%，在 Qwen2.5-7B 等模型上训练；数据包括形式化证明、英文推导等变体，并对比模型自生成的推理样例。

**关键结果数字**：替换 5-40% 时，ProofWriter depth 3 准确率提升最多 15 点，超过 Qwen2.5-14B 与 32B 同语料训练；FOLIO +6.4、BBH 多步子任务 +6.7、GPQA-Diamond +4.4，通用基准基本不变。仅 1% 混合时，模型对 held-out 25 步问题的推导正确率达 93-98%，基线仅 0.3%；同量模型生成的推理样例增益至多为其五分之一。消融显示无逻辑的过程轨迹可恢复 ProofWriter/FOLIO 大部分增益，但 held-out 生成器问题与 web of lies 需要演绎数据；英文推导在 6 个模型、3 个家族有效，提升还能在数学 RL 后保持。

---
title: 'Drift Is Easy, Parsing Is Hard: Diagnosing and Fixing Instruction Following
  Under Code-Switching'
title_zh: 代码切换指令跟随的诊断与修复：漂移易，解析难
authors:
- Ramnath Kumar
- Cho-Jui Hsieh
affiliations:
- University of California, Los Angeles
- Arena
arxiv_id: '2612.41238'
url: https://arxiv.org/abs/2612.41238
pdf_url: https://arxiv.org/pdf/2612.41238
published: '2026-12-24'
collected: '2026-12-28'
category: Eval
direction: 代码切换指令跟随评测与修复
tags:
- code-switching
- instruction following
- benchmark
- multilingual
- self-finetuning
one_liner: CS-IF基准将代码切换指令损失分解为语言漂移与约束解析失败，英文孪生微调可恢复90-93%
practical_value: '- 跨境电商/海外多语言场景中，用户 query 或 prompt 常混用英语和本地语言；若直接用 LLM 做意图识别或生成，需将失败拆成回复语言错误（drift）和约束遗漏（parsing），分别定位优化。

  - 构建评测或训练数据时，为每个混合语言样本生成“英文孪生”（保留相同约束），并用代码验证约束（如要点数量、邮箱格式），可低成本自动化标注，避免纯人工打分偏差。

  - 修复语言漂移不能只靠 prompt 提示“用英文回复”，实验表明仅恢复 23%；更有效的是在模型自身验证过的英文孪生答案上做 SFT，可恢复 90-93%
  且泛化到未见语言对。业务中可收集线上 badcase，翻译成英文，验证后加入微调集。

  - 对 Dravidian 等低资源语言对，否定短语导致解析失败比例高，建议在 prompt 设计或数据增强中显式覆盖本地语言的否定表达。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：现有指令跟随评测多为单语，未覆盖真实用户代码切换（如 Hindi-English 混合）场景。模型在混合语言请求下性能大幅下降，但单一分数掩盖了失败类型。

方法：构建 CS-IF 基准，包含 5,977 个对话、10 个语言对；每个代码切换对话都有英文孪生，二者任务相同且约束可由代码自动验证。将性能损失分解为 drift（回复语言错误）与 parsing failure（约束缺失，不论语言）。评估 13 个模型，并测试两种修复：提示要求英文回复；在模型自身为英文孪生生成的验证通过答案上微调。

结果：所有模型在 CS 下准确率下降 24-56 个百分点。Drift 在法、西、俄语对占主导，且与英文性能正相关；parsing failure 在 Dravidian 语言对的开源模型中占主导，部分由本地否定短语引起。仅提示英文回复最多恢复 23% 差距；在三个四个模型上，基于自身验证答案的微调恢复 90-93%，并能迁移到未见语言对。

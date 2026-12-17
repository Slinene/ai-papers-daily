---
title: Can Weight-Space Programming Replace GRPO for LLM Post-Training?
title_zh: 权重空间编程能否取代 GRPO 进行 LLM 后训练？
authors:
- Kuiye Ding
- Zhen Huang
- Han Chen
- Ying Zhang
- Lu Qin
- Hanchen Wang
affiliations:
- University of Technology Sydney
arxiv_id: '2612.25872'
url: https://arxiv.org/abs/2612.25872
pdf_url: https://arxiv.org/pdf/2612.25872
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: LLM 后训练 · 权重空间编程 vs GRPO
tags:
- Weight-Space Programming
- GRPO
- LLM Post-Training
- Format-Content Split
- Reasoning
one_liner: 通过匹配协议与 Format-Content Split 发现，WSP 主要修复格式与终止，仅 1/20 设置内容提升，不能替代 GRPO
practical_value: '- 在 LLM 推理后训练中，若大量失败源于输出格式不闭合或截断（如 JSON 缺右括号、answer 标签未闭合），可优先尝试
  constrained decoding 或轻量权重编辑，避免上 GRPO 这类高成本梯度训练。

  - 引入 Format-Content Split 评估：把解析成功率与答案正确率分开统计，防止把格式修复误判为推理能力提升；在电商/搜索的 Agent 输出评估中可直接复用。

  - 针对生成式推荐或 Query 推荐场景下的模型输出格式问题，可以尝试缩放 EOS 或终止 token 的 embedding 来控制停止位置，或用规则约束输出，成本低且不改变模型主体能力。

  - WSP 跨任务迁移差，说明针对特定格式问题的权重编辑不具备泛化性；业务上优先用无需训练的解码约束，而不是尝试编辑模型权重。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：GRPO 等强化学习后训练依赖梯度更新，成本高；权重空间编程（WSP）让 frontier LLM agent 直接编辑模型权重，无需梯度，有望低成本替代。需要系统评估 WSP 是否真正提升推理，还是仅修复表面问题。

**方法关键点**：在多个语言模型和四个推理基准上，用匹配协议对比 WSP 与 GRPO；引入 Format-Content Split（FCS）将收益拆分为「恢复未被解析的正确答案」与「真实内容提升」，并做消融和跨任务迁移分析。

**关键结果**：WSP 主要表现为格式与终止修复，而非内容提升。WSP 收益集中于基础答案未解析或截断的题目；在基础答案已解析的题目上，WSP 仅在 20 个设置中 1 个提升，而 GRPO 在 12 个提升。消融显示 WSP 收益主要来自缩放一两个 token 的 embedding（通常是 EOS 或 answer tag token），控制模型停止与答案标记。约束解码无需训练且不改权重，收益与 WSP 相当，且 WSP 编辑跨任务迁移差。

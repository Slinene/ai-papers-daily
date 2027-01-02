---
title: 'Forgetting Is the Easy Part: What Continual Learning Actually Requires, from
  Corrections to Shared Memory'
title_zh: 遗忘只是起点：持续学习所需，从纠错到共享记忆
authors:
- Oliver Zahn
affiliations:
- Sapience Labs
arxiv_id: '2612.51103'
url: https://arxiv.org/abs/2612.51103
pdf_url: https://arxiv.org/pdf/2612.51103
published: '2026-12-31'
collected: '2027-01-02'
category: Training
direction: LLM 持续学习与记忆更新
tags:
- Continual Learning
- Replay
- LoRA
- Fact Store
- Knowledge Editing
- RAG
one_liner: 遗忘靠 replay 即可解决；学变更需显式 old→new 配对，应用变更需可执行样例或检索
practical_value: '- 建立版本化事实/商品/政策 store，变更样本必须显式写 `旧值 -> 新值`；只喂 current rows 模型学不会替代，若
  replay 混入 superseded rows 会让旧值在推理中复活。适用于商品改名、API 迁移、广告策略字段更新。

  - 高频事实更新优先用 RAG / 结构化 store 在 question time 读当前事实：论文在 Wikidata 流和多贡献者任务上 retrieval
  matched/exceeded trained weights，且无需 nightly 训练；把预算放在 store 检索质量上，而不是频繁 LoRA。

  - 如果目标是让 Agent / 工具调用真正使用新事实（生成代码、执行工作流），只做 QA 配对不够，需要 procedural / 可执行样本；论文中 executable
  pass 仅 7–17%，但 procedural rows 显著高于 pairing。

  - 多团队 / 多贡献者知识更新：共享 store at question time 比把各来源 adapter 合并更能迁移组合技能并减少错误归属；权重合并容易挤掉小来源。推荐系统
  / 广告团队可用共享事实库 + 检索解决多来源策略、商品信息更新。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

**动机**
部署后的语言模型与世界脱节：库 API 改名、默认值翻转、事实修订。持续学习要同时满足三件事：保留旧知识、学到“事实已变”、在生成/执行中应用变更。以往工作多关注遗忘，但“会用变更”更难。

**方法关键点**
- 版本化事实 store：同一 key 下保留新旧值，旧值标记 superseded；用 LoRA 在生成行上两阶段训练。
- 真实变更来自 post-cutoff git history；模型包括 Llama-3.1-8B、Qwen2.5-7B，以及 Qwen3.5-397B-A17B（4-bit LoRA）。
- 关键对比条件：current-only replay、仅新值、显式 old→new 配对、bare old→new、错误配对、procedural 可执行代码行。
- 评测分四级：短问答、描述探针、反向探针、代码 stub / 可执行任务。

**关键结果**
- Replay 将遗忘从 50–94% 降到 4–18%（7B 到 397B MoE）；用 store 当前事实渲染的 replay 与保留原始训练行相差 <5pp，且旧值残留仅 4%（保留 superseded 行为 26%）。
- 学“变更”必须显式写 old→new：Llama 39.9%→81.5%，Qwen 31.2%→89.9%；错误配对也被照学；方向符合 Reversal Curse。
- 应用变更难：模型能 rank 新 API 59–88%，但代码 stub 只写对 15–30%；可执行 pass 7–17%；只有 procedural 代码行提升，真实后续库变更修复率 22.2%（Llama）/31.2%（Qwen）。
- 问题时刻读 store 在 Wikidata 流（99.5% vs 97.3%）和多贡献者任务上 matched/exceeded trained weights。

**最值得记住**
遗忘靠 replay 即可解决，学会“替代”需要显式 old→new 配对，而真正“用起来”要靠可执行样例或检索；业务高频事实更新优先选 RAG/store 而不是训练进权重。

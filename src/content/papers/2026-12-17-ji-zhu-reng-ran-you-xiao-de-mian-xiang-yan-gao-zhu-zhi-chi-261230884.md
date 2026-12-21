---
title: 'Remembering What Still Holds: Deploying Versioned Memory for Advertiser Support'
title_zh: 记住仍然有效的：面向广告主支持的版本化记忆部署
authors:
- Ming Xu
- Yiding Sun
- Linfang Shang
- Lingxiang Hu
- Ning Zheng
- Wei Xu
affiliations:
- Tencent
arxiv_id: '2612.30884'
url: https://arxiv.org/abs/2612.30884
pdf_url: https://arxiv.org/pdf/2612.30884
published: '2026-12-17'
collected: '2026-12-21'
category: Agent
direction: Agent 长时记忆版本化更新
tags:
- Agent Memory
- Versioned Memory
- Fact Update
- Temporal Grounding
- LLM
- Advertiser Support
one_liner: 写时区分新增与替换、保留旧记录并链接后继，线上过时事实使用率从11.4%降至2.3%
practical_value: '- 在写路径上显式区分「新增」与「替换」：客服/电市场景中，用户说“也用B”和“改用B代替A”含义不同，写时用分类模型做二阶段决策（选目标记录→限制动作→评分
  add/replace/skip），比读时再让 LLM 推断更可靠。

  - 用版本链接而非删除旧记录：旧 ID/旧产品名可能是指代线索，把旧记录标为 historical 并链接到 successor，检索时把旧记录的高分继承给当前记录，使旧标识能召回当前事实，同时不把旧值当
  current。

  - 用事件时间 guard 防止延迟更新覆盖新值：比较 claim 的 source time 和已存记录的 stored time，若新 claim 更早就禁止
  replace/delete，只存为历史；这对异步写入、消息乱序的 Agent 记忆至关重要。

  - 相似度阈值短路可以省成本：候选相似事实低于阈值直接追加，跳过决策模型，线上 41.2% 写入零决策成本；读路径保留 dated raw excerpts 补偿事实抽取丢掉的细节，尤其对多步指令类信息。'
score: 9
source: huggingface-daily
depth: full_pdf
---

**动机**
广告主客服助手需要记录广告主账户、活动等长期事实，但事实会随时间变化：例如“我们也在用账户B”意味着 A 和 B 都有效，而“用B代替A”则让 A 成为历史。旧记录不能删除，因为用户可能用旧 ID 指代活动；但也不能作为当前事实参与回答。单纯追加历史会让模型混淆，只保留最新值会丢失旧的指代线索。

**方法关键点**
- 写路径后台异步：抽取 claims → bge-m3 相似检索 → MEMJEV 决策模型（Qwen3.8-27B + LoRA + 24-slot 分类头，二阶段：选目标记录或 NONE，时间检查后对 add/replace/skip 评分）。
- 写时版本化：replace 将旧记录标为 historical 并链接到 successor；add 保留两者；冲突保留证据；相似度低于 0.60 直接追加，跳过决策模型，覆盖 41.2% 写入。
- 事件时间 guard：若新 claim 的 source time 早于已存记录的 stored time，禁止 replace/delete，防止延迟更新覆盖新值。
- 读路径：dense + BM25+ 混合检索，检索到退休记录时把分数继承给当前记录，使旧标识能召回当前事实；同时附加最多 5 条 dated raw excerpts 保留原始细节。
- 工程优化：后台批处理写入，读延迟中位 38ms、P95 92ms；内存块放在固定前缀后，input-token cache 命中率 88.9%；索引只在底层记录变化时重建，长历史账户查找从 700ms 降到 170ms。

**关键实验**
线上两周 A/B（各 200 个 returning accounts 专家评审）：过时事实使用率从 11.4% 降至 2.3%，满意率从 64.2% 升至 72.8%，重复提问从 14.8% 降至 6.1%。离线 Ad-MemBench（540 题，217 题含事实变更）：完整性 93.70%，stale 率 0.46%；对比 raw-turn RAG k=16 为 90.56% / 1.38%，Mem0 k=2 为 76.11% / 10.14%。重放 106 个替换/否定更新：append-only 存储 106 次都把旧事实当 current，版本化后仅 7 次。

**最值得记住的一句话**
把“新增 vs 替换”的判断前移到写时，并用版本链接让旧标识可检索但不作为当前事实，是降低 Agent 使用过时信息的关键。

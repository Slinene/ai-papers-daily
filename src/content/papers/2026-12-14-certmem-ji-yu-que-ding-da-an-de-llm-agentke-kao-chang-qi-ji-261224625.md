---
title: 'CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers'
title_zh: CertMem：基于确定答案的LLM Agent可靠长期记忆
authors:
- Enhao Huang
- Kaichun Hu
- Yiming Li
- Mengze Hong
- Di Jiang
- Wangze Ni
- Zhan Qin
- Kui Ren
affiliations:
- Zhejiang University
- Nanyang Technological University
- Hong Kong Polytechnic University
arxiv_id: '2612.24625'
url: https://arxiv.org/abs/2612.24625
pdf_url: https://arxiv.org/pdf/2612.24625
published: '2026-12-14'
collected: '2026-12-17'
category: Agent
direction: Agent 长期记忆 · 一致查询回答
tags:
- LLM Agents
- Long-term Memory
- Certain Answers
- Consistent Query Answering
- Conflict Resolution
- Memory Reliability
one_liner: 将不一致数据库的确定答案引入Agent记忆，只返回所有优先修复一致的值，大幅降低静默错误
practical_value: '- 用户画像/商品属性等事实更新可采用“版本+偏序优先级”存储，不再简单覆盖：按来源可信度（如用户自报 > 推断 > 外部报告）和有效时间排序，未定版本保持不可比，避免静默选择。

  - 依赖规则显式建模：例如用户偏好标签依赖于会员等级/生命周期阶段，当源属性变化时自动派生新版本或标记未知，而非保留过期值。

  - 回答接口返回“确定/不确定/未存储/未找到”四态，不确定时给出原因而非候选值，防止下游Agent自行猜选；可将此类工具集成到推荐Agent的memory查询中。

  - 路径查询在引擎内部完成，而不是让Agent多步调用拼装，减少错误拆分和token消耗；topic问题可返回所有确定事实兜底。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**  
现有LLM agent长期记忆隐含“单一赢家”假设，通过覆盖、最新时间或LLM判断解决冲突。当证据仅部分有序（未注明日期、来源可信度不同、依赖变化、删除）时，会返回自信但无依据的错误答案。该问题无法通过更好提示或更大模型解决，因为输出单值无法表达不确定性。借鉴不一致数据库的consistent query answering，提出CertMem。

**方法关键点**  
- LLM只负责边界：从会话提取事实/依赖规则/删除请求，将问题翻译为路径查询；决策由确定性引擎完成。
- 存储版本化键值对，按偏序优先级排序（可信来源优先，同等信任下较晚有效时间优先，无日期版本不可比），支持依赖规则和tombstone删除。
- 回答时计算所有preferred repair，仅返回所有修复都同意的值；否则报告不确定及原因（如两个版本不可比、依赖已变化）。
- 查询为rooted path query，引擎采用set-valued walk，保证soundness、maximality（在一定条件下）、order-independence和多项式时间。

**关键实验**  
- 三个数据集：MEME（多实体演化记忆）、FactConsolidation（总序冲突）、FC-PO（构造的部分有序冲突变体）；两个agent harnesses（opencode、mini-swe-agent），三个LLM骨干（GPT-6 Luna、GLM-5.3 Flash、DeepSeek V4.1 Flash），对比7个baseline（全文上下文、File+grep、BM25、Mem0、valid-time overwrite、PRA、CoMMA）。
- CertMem在MEME上正确率84.3–94.7%，错误率4.1–6.8%，baseline错误率19.0–51.3%；FC-PO错误率1.0–3.8%，baseline 13.1–34.8%；标准FC上与最强baseline相当；tokens per question比全文上下文少2–46倍，且不随记忆大小增长。

**最值得记住的一句话**  
可靠性来自数据库语义而非LLM判断，只返回每个可能修复都支持的值，不确定时明确说明原因。

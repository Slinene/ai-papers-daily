---
title: 'RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon
  Agent Memory'
title_zh: RepeatMem：长时程 Agent 记忆中的范围感知检索
authors:
- Seonho An
- Min-Soo Kim
affiliations:
- KAIST
arxiv_id: '2612.34253'
url: https://arxiv.org/abs/2612.34253
pdf_url: https://arxiv.org/pdf/2612.34253
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: Agent 长期记忆 · 范围感知检索
tags:
- Agent Memory
- Scope-Aware Retrieval
- Boolean Query
- Posting Lists
- Retrieval Fusion
- Long-Horizon Agents
one_liner: 将查询范围解析前移到写入时物化 key-to-session 索引，实现高效完整证据召回
practical_value: '- 可借鉴「倒排索引 + 受控 DSL」做范围完整召回：在电商/用户行为场景，对会话/用户历史抽取实体、类目、动作、偏好等 key，写入
  key→session 倒排表；查询时用 LLM 把「买过 A 没买过 B」「看过 A 类目且未点击 B 商品」编译为布尔表达式，通过集合运算召回更多被语义召回漏掉的证据。

  - 融合方式轻量：用 RRF 把 scope-aware 候选与现有向量/语义召回结果融合，不改动原生 memory 或推荐主链路即可增强；注意固定输出位时 RRF
  可能挤掉高置信原生结果，可考虑保留原生高置信项或加入保护逻辑。

  - 成本控制思路：相比全量 LLM 扫描，物化 posting list 后查询阶段只做集合运算 + Hamming 距离 + IDF 排序，LLM 只用于编译受限
  DSL，显著降低延迟。工程上适合高 QPS 的 query 理解或召回服务，且 DSL 经 AST 白名单校验，安全可控。

  - 对客服助手/Agent 长期记忆：将历史交互中的项目、日期、偏好提取为 key 后，可支持「过去 30 天提到的项目 A 但未提到项目 B」这类聚合/知识更新查询，提高下游回答可靠性；需同步继承访问控制与删除策略，避免结构化索引放大隐私风险。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
长时程 LLM Agent 越来越依赖外部记忆，但范围完整查询（Scope-Complete Query, SCQ）仍是难题：聚合类、知识更新类查询要求召回查询范围内的所有证据，漏掉一条就会改变答案；而检索到的内容本身无法提示还有证据被遗漏。现有 full-scan 覆盖全但每次查询都要扫全库，成本过高；cascading 先轻量召回再精排则可能不可逆地漏掉关键 session；迭代检索也无法可靠检测遗漏。

**方法关键点**
- 写入时物化索引：对每个新 session，用 key generator 抽取实体、项目、对象、动作、偏好、日期、技术概念等 key，建立 key→session posting list，把范围解析前移。
- 查询时编译：LLM 将自然语言 query 编译为受限 Python-like DSL 表达式，仅允许 `key("e")`、`and`、`or`、`not`、`none()`；通过 AST 白名单解析为布尔选择程序。
- 候选召回与排序：对布尔程序求 truth cubes（必需 key 集合 + 禁止 key 集合），从 posting list 并集取候选；用最小 Hamming 距离 + IDF 加权排序，保留部分匹配以支持跨 session 分布式证据。
- 融合：将 scope-aware 排名与原生 AML 检索结果通过 RRF 融合，去噪并补充原生结果中缺失的 in-scope session。

**实验结果**
在 LongMemEval、BEAM、MemBench 三个基准上，将 RepeatMem 接入 Mem0、A-Mem、LightMem 三种 Agent 记忆系统：9 个组合的 Recall@10 和 nDCG@10 全部提升，平均分别 +16.0 和 +14.2 个百分点；完整证据覆盖指标 FC@10 在 8/9 组合提升，最高 +62.2 个百分点。下游回答 LLM-as-a-Judge win rate 50.4%–65.7%。效率上，推理 1.2s/query，比 full-scan 快 10.9 倍；索引存储仅 0.26–0.46MB，低于三种原生记忆系统。

**一句话结论**
把 scope resolution 从查询时搬到写入时，用物化 posting list + 布尔程序检索，是兼顾完整召回与成本的关键。

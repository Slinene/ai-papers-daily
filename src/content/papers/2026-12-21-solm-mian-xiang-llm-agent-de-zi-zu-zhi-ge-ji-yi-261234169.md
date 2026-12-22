---
title: 'SOLM: Self-Organizing Lattice Memory for LLM Agents'
title_zh: SOLM：面向 LLM Agent 的自组织格记忆
authors:
- Asrith Dasari
affiliations:
- ServiceNow
arxiv_id: '2612.34169'
url: https://arxiv.org/abs/2612.34169
pdf_url: https://arxiv.org/pdf/2612.34169
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: Agent 长时记忆架构优化
tags:
- LLM agents
- long-term memory
- self-organizing lattice
- weak links
- embedding retrieval
- efficiency
one_liner: 零 LLM 调用构建自组织格记忆，以弱连接缓解聚合稀释，实现固定查询成本的高效长时记忆
practical_value: '- 纯 embedding 自组织记忆结构：在电商/广告 Agent 的会话记忆或用户长期画像更新中，可用嵌入聚类/分裂替代每次调用
  LLM 的结构化，仅用轻量模型做重要性打分，降低线上成本与吞吐压力。

  - 弱连接解决 centroid 与 query 失配：在向量检索/聚类召回时，主动保留跨分支连接或增加多 probe 策略，避免因聚类质心表达不准导致整支被丢弃；可迁移到推荐索引或
  RAG 记忆的 graph/树结构中。

  - 固定 LLM 调用策略：查询生成阶段只做一次 LLM 调用，检索上下文按 top-k 预算扩展，准确率从 top-5 到 top-15 提升至 86%，适合预算可控、需要可预测延迟的在线服务。

  - 学术贡献明显，业务落地需注意嵌入质量与记忆规模；对已有向量库或层次索引的系统，可先尝试加弱连接边和量化分裂作为低成本改进。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

## 动机
LLM agent 长期记忆需要结构化管理不断增长的历史。现有架构（A-Mem、MemTree、Zep）在每次插入时使用多次 LLM 调用（生成结构化笔记、重新聚合祖先节点、抽取实体关系），构建成本随记忆量增长，吞吐直接受推理容量限制。

## 方法关键点
SOLM 的结构构建完全零 LLM 调用，仅依赖 embedding：自底向上放置、量化误差驱动分裂、跨分支弱连接。其唯一 LLM 使用是查询时一次固定生成调用，以及每条消息一次廉价小模型重要性打分，成本远低于按记忆量扩展的方案。弱连接专门解决“聚合稀释”：簇质心可能不像查询，但簇内某个成员匹配良好，导致整支被错误丢弃。

## 关键结果
LongMemEval-S 上，控制消融（3 次均值）显示弱连接带来相对 7.7% 的准确率提升（68.6%→74.0%）；在几乎相同的检索上下文大小下，SOLM 比 flat similarity-retrieval 基线相对提升 13.8%（76.0% vs 66.7%）；top-5/10/15 检索记忆上下文准确率分别为 76.0%、83.0%、86.0%。结果表明竞争性长时记忆准确率不需要 LLM 使用随记忆量线性扩展。

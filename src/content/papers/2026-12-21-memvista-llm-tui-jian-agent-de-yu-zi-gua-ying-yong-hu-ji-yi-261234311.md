---
title: 'MemVista: Domain-Adaptive User Memory Evolution for LLM Recommendation Agents'
title_zh: MemVista：LLM 推荐 Agent 的域自适应用户记忆演化
authors:
- Ziyi Ni
- Wangzi Yao
- Zhiyu Pan
- Zhiwei Fang
- Changping Peng
- Ching Law
affiliations:
- Institute of Automation, Chinese Academy of Sciences
- JD.com
arxiv_id: '2612.34311'
url: https://arxiv.org/abs/2612.34311
pdf_url: https://arxiv.org/pdf/2612.34311
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: LLM 推荐 Agent 记忆内容演化
tags:
- Memory Evolution
- LLM Recommendation
- Facet Learning
- User Profiling
- Domain Adaptation
- Agent Memory
one_liner: 从下一项推荐错误中学习域共享记忆 facets，指导历史证据提取与画像压缩，固定排序 prompt 提升多域推荐精度
practical_value: '- 在用户画像/记忆系统中，把「保留哪些历史事实」作为可学习对象，而不是只调 memory 读写器；从线上推荐错误中诊断缺失证据并提炼成
  domain-specific facets，指导 extraction 与 synthesis，可直接嵌入电商 agent 的 user profile 构建。

  - 工程上做信息选择而非加 token：预算固定 256 token 的 facet-guided profile 超过 1024 token 的 no-facet
  基线；优先优化“记什么”，而不是扩大上下文窗口或堆更多用户行为。

  - 架构上把 facet 只放在 memory constructor，不进 ranker prompt，排序策略固定，便于复用和灰度；冻结后的 facets
  能迁移到直接摘要或其他分层记忆管理器（如 MARS），无需重新搜索。

  - 学习流程采用严格验证提升才接受，reflector 只看 aggregate validation accuracy，不看每个 validation case
  的 label；避免信息泄露与过拟合，适合生产环境定期离线迭代。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**  
推荐系统的 user memory 通常有 token 预算，丢掉有用历史证据后下游策略无法恢复。哪些历史区分值得保留与域高度相关：距离、阅读进度等无法从域描述直接推出。已有 Agent memory 工作多聚焦读写机制，记忆内容多由固定 taxonomy/template 决定。MemVista 把记忆内容本身作为学习对象，从推荐错误中进化 domain-shared facets。

**方法关键点**  
- 固定 memory 架构和 ranking prompt：profile 构建分 extract 与 synthesize 两阶段，facets 只进入这两步，不进入 ranker。  
- facets 是自然语言 spec，指定要提取和保留的历史区分；每个域共享一组，最多 12 条、768 tokens。  
- 进化循环：reflector 诊断训练错误，proposer 提出完整 facet 集，重建 validation profiles 并由固定推荐器计算准确率，仅严格提升才接受；最多 12 轮。  
- 测试冻结 facets；profile 仅由 history 构建，无候选信息，排序 prompt 固定。

**关键实验**  
在 Goodreads、Yelp、10 个 Amazon Reviews 2023 域上做 next-item 候选选择（10 选 1），对比 SASRec、BPR、LightGCN、LLMRank、AgentCF、iAgent/i2Agent、MemRec。GLM-5.2 上 MemVista macro 0.510，比 MemRec 0.407 高 10.3 pp，比 No facets 0.367 高 14.3 pp。与 pooled errors / shuffled facets 比分别 +4.4 / +5.8 pp，证明 domain grouping 重要；target-aware 诊断相比 w/o correctness / w/o target 高 10.7 / 9.0 pp。冻结 facets 迁移到 direct summarization 和 MARS，分别 +12.3 / +11.8 pp；256 token + facets 超过 1,024 token no-facets（51.0 vs 44.1）。受控 fact exchange 中，注入 learned-only older facts 带来 1.5–1.8 pp 增益。

最值得记住的一句话：学习“记住什么”比优化“怎么读/写”更重要——在预算内选择正确的历史事实，固定 ranker 也能显著提升推荐效果。

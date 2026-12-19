---
title: 'Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided
  Task Synthesis'
title_zh: 在能力前沿训练：策略引导任务合成的自改进搜索智能体
authors:
- Siqi Miao
- Xuehan Xiong
- Youbao Tang
- Bo Wu
- Pan Li
- Ting Yu
affiliations:
- Georgia Institute of Technology
- Google Cloud AI
- Google Research
arxiv_id: '2612.28290'
url: https://arxiv.org/abs/2612.28290
pdf_url: https://arxiv.org/pdf/2612.28290
published: '2026-12-17'
collected: '2026-12-19'
category: Agent
direction: 搜索Agent自改进训练 · 任务合成
tags:
- Search Agent
- Self-Improving
- Task Synthesis
- RL
- Local Search Environment
- Claim Checklist
one_liner: 用策略引导任务合成与本地搜索环境，把35B搜索Agent从17.5%训到73.1%并逼近前沿模型
practical_value: '- 在电商/广告搜索 Agent 训练中先建本地模拟检索环境：用 BM25+RRF+同一 LLM reranker 校准线上搜索，可大幅降低
  rollout 成本并保持策略可迁移；商品库/内容库可以做类似 645M 级沙盒支撑大规模 SFT/RL。

  - 用「当前策略引导任务合成」做课程：拿当前模型跑候选 query/任务，筛掉能秒解或含歧义的样本，保留模型失败且验证合理的难题；比固定题库更利于线上搜索/推荐
  Agent 持续提升。

  - 奖励加 outcome gate：只在最终答案正确时才给解释完整度、召回保留率等辅助分，防止 reward hacking；对应推荐场景，只在最终命中时奖励解释质量，避免模型学会说好话但不提升转化。

  - 长轨迹异步 RL 与 test-time scaling 可复用：完成一组更新一组、token age + IcePop 剪枝、gradient accumulation
  from buffer；同一 checkpoint 部署两个 searcher + 一个 verifier，多智能体互查可低成本提升 3-4 个百分点。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**
搜索是 LLM agent 获取外部证据的核心能力，但训练长程搜索 agent 有三个难点：live web search 成本高、可验证且能持续难住当前策略的题目难造、长轨迹 RL 的同步与奖励设计不稳定。

**方法关键点**
- 本地搜索环境：覆盖 645M 文档，search 用三路 BM25（标题/全文/段落）+ weighted RRF + LLM reranker，visit 用辅助 LLM 抽取证据；与 live search 校准后，本地 retriever top10 支持页召回 73.9%，snippet 盲评接近持平。
- 证据图：从 Wikipedia 超链接子图出发，LLM 抽取 subject-relation-object 三元组，构建多路径指向同一答案的 evidence graph。
- 两套任务合成：高通量 loop 批量筛草稿、质量 critic 排序、blind solver 测难度；验证引导 loop 用 graph verifier 与 search verifier 查每条 clue 是否成立、是否存在其他答案。高通量 loop 每小时产量约 10 倍，验证 loop 质量盲评胜率 94.1%。
- 训练：Qwen3.5-35B-A3B 先 SFT 冷启动，再做异步 GRPO；奖励 = 正确性 Y * (1 - 0.2*Q - 0.1*L)，Q 是 final report 漏掉的 checklist claims 比例，L 是 compaction notes 丢失 claims 比例，辅助分只在答案正确时生效。异步更新引入 token age、IcePop 重要性采样与动态采样。

**关键结果**
内部评测从 base 17.5% → SFT 46.8% → RL round1 69.6% → round2 73.1%。Cirrus-Search-35B 在 BrowseComp-Plus 固定语料上 95.5%，live BrowseComp 85.6%、HLE 55.4%、DeepSearchQA 88.0%、WideSearch 79.5%；多智能体 Cirrus-Search-35B-M 进一步到 89.1%、59.4%、90.9%，达到 35B 及以下模型领先水平。

**最值得记住的一句话**：把解释/召回保留等辅助奖励都以答案正确为门槛，才能让模型提升搜索质量，而不是只优化看起来好的中间产物。

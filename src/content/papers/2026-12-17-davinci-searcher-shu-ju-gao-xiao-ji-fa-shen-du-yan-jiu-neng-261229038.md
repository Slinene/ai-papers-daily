---
title: 'daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently'
title_zh: daVinci-Searcher：数据高效激发深度研究能力
authors:
- Yikun Wang
- Zhen Huang
- Xuefeng Li
- Chenglin Li
- Shijie Xia
- Pengfei Liu
affiliations:
- Fudan University
- Shanghai Jiao Tong University
- Zhejiang University
- Shanghai Innovation Institute
- GAIR
arxiv_id: '2612.29038'
url: https://arxiv.org/abs/2612.29038
pdf_url: https://arxiv.org/pdf/2612.29038
published: '2026-12-17'
collected: '2026-12-18'
category: Agent
direction: 深度研究 Agent 数据高效 SFT
tags:
- Deep Research Agent
- Data Efficient SFT
- Loop-aware Filtering
- Synthetic Trajectories
- BrowseComp
one_liner: 仅用 2,000 条精选轨迹 SFT，35B 深度研究 agent 在 BrowseComp 达 66.4%，超过同 backbone 更大数据训练表现。
practical_value: '- **轨迹质量过滤**：对搜索/导购 agent 的 SFT 数据，除 final answer 正确性外，重点筛除“循环推理”。可直接用每轮最大
  reasoning token 数或重复 n-gram 作为低质量代理，低成本提升数据效率；电商客服/导购场景尤其适用。

  - **任务合成可复用**：基于商品/类目知识图谱构造多跳可验证查询，用“实体模糊化 + 扩展实体线索”控制难度，确保模型必须进行多轮检索而不是记忆；可用数据库查询验证答案唯一性后再生成训练样本。

  - **训练设置参考**：2K 精选轨迹 + 256K 上下文 + sample packing 是性价比甜点；不必一味扩大数据量。可放宽对错误轨迹的排斥，但避免纯错误轨迹导致分布偏移。

  - **推理上下文管理**：长程搜索中用 discard-all 清空历史可提升准确率 20+ 点，但生成时间约 2.25 倍；在实时性要求高的推荐/搜索 agent
  中需权衡，可针对高难 query 选择性启用。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
深度研究 agent 需长程检索与证据整合，现有开源方案依赖数万条合成轨迹；能否仅用少量高质量轨迹通过 SFT 高效激发该能力？这要求同时提升任务难度与轨迹质量。

### 方法关键点
- **任务合成**：基于 Wikidata 子图，用根路径模糊实体数量控制难度，显式扩展实体帮助歧义消除；可执行 conjunctive query 验证答案唯一性，LLM 审计 + 封闭书筛选确保必须外部检索。
- **轨迹过滤**：教师模型生成 ReAct 轨迹（web search / visit / code exec）；发现 looping reasoning，提出以单轮最大推理 token 数作为循环代理，过滤超长及工具调用过少/过多轨迹；保留正确与错误轨迹。
- **SFT**：仅用 2,000 条轨迹微调 Qwen3.5-35B-A3B；256K 上下文，sample packing，损失仅计算 assistant token。

### 关键结果
- 35B 模型在 BrowseComp 66.4、BC-zh 60.8、BC-plus 73.6、HLE Verified 39.7、GAIA-text 82.0、xbench 54.0，宏平均 62.8。
- 同一 backbone 在 S1-DR 15K 与 Red-Searcher 10K 上为 44.7 / 50.2，2K 精选数据反超。
- loop-aware filtering 使 BC-zh +21.7、BC +33.8 个百分点；正确/混合轨迹效果接近，纯错误轨迹下降；discard-all 提升 20-26 点但耗时约 2.25 倍。

### 一句话
任务难度和轨迹质量（去循环冗余）比数据量更重要。

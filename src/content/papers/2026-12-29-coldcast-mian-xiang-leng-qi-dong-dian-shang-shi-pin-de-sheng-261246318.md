---
title: 'ColdCast: Building and Operating a Generative Audience Index for Cold-Start
  Commerce Videos'
title_zh: ColdCast：面向冷启动电商视频的生成式受众索引系统
authors:
- Ling Li
- Liu Chenxu
- Chi Zhang
- Yusi Zhang
affiliations:
- ByteDance
arxiv_id: '2612.46318'
url: https://arxiv.org/abs/2612.46318
pdf_url: https://arxiv.org/pdf/2612.46318
published: '2026-12-29'
collected: '2026-12-31'
category: GenRec
direction: 生成式检索 · 冷启动受众索引
tags:
- cold-start recommendation
- generative retrieval
- Semantic ID
- audience targeting
- two-sided experiment
- LLM
one_liner: 用 LLM 从视频内容反向生成行为量化 USID 受众码，再以倒排索引服务新视频冷启动推荐
practical_value: '- **可直接复用的架构**：对用户行为向量做残差 k-means，把连续 embedding 离散成 3-token Semantic
  ID，再用 LLM 从 item 内容/早期反馈生成同一 codebook 里的受众码，线上只查倒排索引。这套把生成式模型变成异步离线能力，适合电商/广告冷启动
  item 或新广告计划。

  - **多行为生成要共享 context、隔离 target**：用 [ORDER]/[CLICK]/[CART] 这类 task token 共享同一视频编码，设计
  causal mask 让各分支互不影响，并把同 cell 的多行为 label 同时监督。这样省 3 倍输入长度，对多目标生成式推荐/Agent 决策有直接借鉴意义。

  - **评估必须匹配列表长度和容量竞争**：只看 recall 会被长列表骗过。上线前应做 equal storage + hour/audience 对齐，再测算替换现有候选带来的
  displacement offset。cap 越小，竞争损耗越大，这决定生成式召回是否值得接入。

  - **冷启动实验要双侧随机**：只 randomize user 会因 treatment 使视频退出 cold start 而干扰对照；user/creator
  双侧独立随机可减少这种 spillover。同时建议把初始分发 GMV 和全推荐 GMV 分开看，避免把流量转移误读为增量。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
短视频电商里，新视频没有任何反馈也要先触达一批观众。传统工业推荐是 user → item 的检索，但新视频冷启动需要反向解决 item → audience 的问题。视频文案、商品元数据中往往已经隐含受众线索，系统要把它翻译成可检索的用户群。

**方法关键点**
- 把用户 co-engagement 行为向量做 ZCA 白化、L2 归一化、残差 k-means，量化成三 token 的 User Semantic ID（128×64×32，共 262,144 个 audience cell），codebook 固定跨视频共享。
- 用 Qwen3-VL-2B text-only backbone，先 CPT 学习 USID token 嵌入，再做行为条件 SFT：共享视频 context，按 [ORDER]/[CLICK]/[CART] 分支生成受众码；通过 causal mask 隔离分支，重复受众在多个行为 label 中共享。
- 推理时对每个行为 beam search 生成 top-K USID，每小时异步更新倒排索引；线上用户请求只需查自己的 USID posting list，无需跑 LLM。

**关键实验**
对比 DSSM 等 baseline，验证集 16,226 个视频：content-only order Recall@10 从 5.83% 到 7.04%，加 history 从 7.16% 到 12.05%。百万输入 replay 中，等存储下 click recall +0.44pp，但按 hour+audience 对齐列表长度后优势缩到 +0.21pp；cap=5 时对竞争视频的 loss 抵消 71% 收益，cap=70 时抵消 31%。7,235 个无反馈视频的首次预测，首日点击 audience match 从 DSSM 0.507% 升到 0.783%。20 天双侧随机线上实验：7 天有销量视频占比 +2.40%，初始分发 GMV/用户 +6.25%，但全推荐电商视频 GMV/用户 -0.57%。

**最值得记住的一句话**：冷启动生成式受众索引真正上线时，主要瓶颈不是模型召回，而是索引容量竞争——不控制列表长度会严重高估收益。

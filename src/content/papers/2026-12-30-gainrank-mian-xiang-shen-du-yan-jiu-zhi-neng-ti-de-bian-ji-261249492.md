---
title: 'GainRank: Marginal-Gain Reranking for Deep-Research Agents'
title_zh: GainRank：面向深度研究智能体的边际增益重排
authors:
- Haodong Chen
- Shuai Wang
- Shengyao Zhuang
- Guido Zuccon
- Teerapong Leelanupab
affiliations:
- The University of Queensland
- Keenable.ai
arxiv_id: '2612.49492'
url: https://arxiv.org/abs/2612.49492
pdf_url: https://arxiv.org/pdf/2612.49492
published: '2026-12-30'
collected: '2027-01-01'
category: Agent
direction: Agent 搜索重排 · marginal gain
tags:
- marginal gain
- reranking
- deep-research agents
- LLM supervision
- cross-encoder
- agentic search
one_liner: 用已访问文档覆盖度估计边际增益，训练轻量交叉编码器重排，提升深度研究智能体准确率并减少搜索步数
practical_value: '- 在会话式搜索/推荐链路中，利用用户已曝光/已点击/已读历史作为“覆盖度”参考，对候选做去冗余重排：候选的相关性固然重要，但若其信息已被历史覆盖，应降低排序。可实现为轻量
  reranker 输入历史摘要（标题/短解释）与候选，输出 relevance 和 coverage 的乘积。

  - 离线用 LLM 生成 marginal gain 标签训练小型 cross-encoder，在线避免每个候选两次 LLM 请求：例如用 Qwen3.5-27B
  对轨迹中候选批量标注 relevance/coverage，然后微调 0.6B reranker，线上只需单次前向。该模式适合电商多路召回后精排或对话推荐中的多轮去重。

  - 输入历史时不必给完整文档，只保留 title + 每次访问后的 agent 解释（或用户反馈摘要），候选截断 512 tokens，总输入 cap 8,192
  并 drop 最旧历史。这种编码方式在长 session 中兼顾效果和计算，可直接迁移到基于 LLM 的会话重排/推荐模型。

  - 训练目标用 pointwise BCE + listwise softmax（温度 0.2）联合，能充分利用列表内对比信号；同时该模型用单一 BM25 轨迹训练，可泛化到多种
  dense/sparse retriever 和不同 agent 模型，适合一次训练多场景复用。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**  
深度研究 agent 在多轮搜索中不断积累证据，但传统 relevance reranker 只按当前 query 相关度排序，可能把已读过的相似文档反复推到 top 位，挤占新证据曝光，浪费搜索步数和 token。需要重排时考虑已访问历史，优先返回相关且未被覆盖的候选。

**方法关键点**  
- 边际增益定义：g = p_rel × (1 - p_cov)，通过离线 LLM 分别判断 relevance 和 coverage，避免直接打分。  
- 概念验证：Qwen3.5-27B 在线 judge 比 relevance reranker 减少 2.6 steps 和约 30% prompt tokens。  
- 训练：用 Qwen3.5-27B 对 5,638 条轨迹的 2.45M 候选生成 gain 标签，微调 Qwen3-Reranker-0.6B；输入包含主问题、pre-search reasoning、子查询、访问历史（标题 + 访问后解释）和候选前 512 tokens；pointwise BCE + listwise softmax 交叉熵联合训练。  
- 推理：对 top100 候选打分取 top10，不修改 retriever/agent/index。

**关键结果**  
- 在 InfoSeek-Eval 和 BrowseComp-Plus 上，官方判题准确率平均提升 7.0 和 8.0 个百分点，同时减少 agent steps。  
- 跨 8 个 first-stage retrievers 和 6 个 agent backbones 泛化有效；相对同架构 Qwen3-Reranker 基座，准确率提高 2.1–9.2 pp。  
- 消融：visit history 贡献 +3.9 pp；gain 监督比 relevance-only +4.9 pp；novelty-only 反而掉点。  
- 轨迹分析：GainRank 把 visited-ahead pairs 从 56–63% 降到 5.7%（gold），更早暴露 gold docs；在 20 turn 小预算下优势最明显。

**最值得记住的一句话**  
把已访问内容作为覆盖参考来估计候选的边际增益，是在不改变主链路的情况下，让 agent 用更少步数获得更多有效证据的高性价比重排方案。

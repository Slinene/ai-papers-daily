---
title: 'LaMR: Latent Memory for Long-Horizon Recommendation Agents'
title_zh: LaMR：面向长时程推荐代理的潜在记忆
authors:
- Chengliang Liu
- Haohao Qu
- Wenqi Fan
- Qing Li
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2612.50101'
url: https://arxiv.org/abs/2612.50101
pdf_url: https://arxiv.org/pdf/2612.50101
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 长时程推荐 Agent 的连续潜在记忆
tags:
- Latent Memory
- RecAgent
- LLM4Rec
- Semantic-Collaborative Codebook
- Next-Item Prediction
- Inference Efficiency
one_liner: 用固定大小 LLM 隐藏状态作为用户记忆，结合语义-协同码本与链式训练，在长时程推荐中实现高精度与恒定低成本
practical_value: '- 用连续 latent memory 替换文本 profile：在用户交互序列上维护固定大小 memory slots 的 hidden
  state，避免每次请求的 autoregressive 文本生成，线上只跑一次 bounded forward pass；这种架构可直接迁移到电商/广告的 long-session
  用户建模，把历史压缩到 64KB 甚至更小，延迟与历史长度解耦。

  - SCC 的冷启动编码方式值得借鉴：语义 embedding 与 LightGCN 协同 embedding 联合驱动 soft codebook，训练时对
  warm item 随机 drop 协同分支，让纯语义路径也能蒸馏协同先验；冷 item 只用语义即可得到有协同感知的 code，适合新品/长尾 item 的生成式推荐与检索。

  - 读取时避免单向量稀释：LLM 侧读码状态做指令推理，同时用 backbone-free 的 code-space similarity anchor 对历史
  item 和候选做精确匹配；工程上可把历史 item ID 和 codes 存成几百字节/用户，用 ANN 检索，兼顾细粒度匹配与低成本。

  - 训练策略可复用：链式 next-item prediction 在序列每个前缀位置给出监督，比终端 RL 更稠密、更好训练；配合每 4 个 block 截断
  BPTT，可控制显存和梯度传播，适合有丰富点击/购买序列的推荐 Agent 微调。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

动机：
长时程推荐代理（RecAgents）基于 LLM，需要记忆不断增长的用户交互历史。现有文本记忆方案让 LLM 额外生成文本 summary，既贵又不可微，还丢失协同信号；重读全文则 latency/token 随历史线性上涨。连续潜在记忆可省去解码，但面临冷启动写入、固定容量读出稀释、无文本目标的信用分配三个难点。

方法关键点：
- 记忆状态：固定大小 LLM hidden state（M=8 slots，64KB on Qwen3-8B），请求无关，增量更新。
- SCC：每个 item 写成 K=4 个 256 维连续 token，由 frozen semantic encoder + LightGCN collaborative embedding 联合驱动；用 K-way cosine soft quantization，无 straight-through；modality dropout 让冷 item 只走语义路径但蒸馏协同先验。
- RMU：将 W=3 个 item block 与 memory slots 一起做一次前向，取 slot 位置的 last-layer hidden states 作为新记忆，一个 generation-free pass，延迟平坦。
- Anchored reading：LLM 侧读固定状态和 tail/instruction，输出 readout token 向量打分；同时用 SCC code-space similarity anchor 对历史 item 和候选做轻量精确检索，防止单向量稀释。
- 训练：由于更新可微，用链式 next-item prediction 对采样前缀位置密集监督，无需文本重构或稀疏 RL；截断 BPTT (Lbp=4) 控制梯度范围。

关键结果：
在 InstructRec 三个域（Books, Goodreads, Yelp）上，LaMR 在 H@1 等全部指标上优于所有外部 baseline；较 Full-text LLM 提升 H@1 60.1%（Books）、33.6%（Yelp）、143.4%（Goodreads）；较 TALLRec 提升 +0.0316/ +0.1933/ +0.1719。Goodreads 上 LaMR H@1=0.5498，比文本记忆代理最高 0.2230，提升 2.4x；稳态 serving cost 0.017 GPU-s/req，比 text-memory agent 低 47–1247x，latency 43.0→43.3ms 保持平坦（full-text 1.2→5.8s, ReMem 72→543s）。消融显示去掉 retrieval anchor 掉 0.087，去掉 RMU 掉 0.017，去掉密集监督掉 0.023，验证各组件。

最值得记住的一句话：连续可微的 latent memory + 语义协同码本，能在几乎恒定的推理成本下把长时程推荐代理拉到超过全文 LLM 和文本记忆 agent 的水平。

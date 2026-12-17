---
title: 'CoSearch: Cooperative Estimation across Memory and SSD for Graph-Based Vector
  Search'
title_zh: CoSearch：基于内存与 SSD 协同估计的图向量搜索
authors:
- Kejing Lu
- Zhenpeng Pan
- Yoshiharu Ishikawa
- Chuan Xiao
- Ye Yuan
- Jianbin Qin
affiliations:
- University of Yamanashi
- Beijing Institute of Technology
- Nagoya University
- Osaka University
- Shenzhen University
arxiv_id: '2612.24657'
url: https://arxiv.org/abs/2612.24657
pdf_url: https://arxiv.org/pdf/2612.24657
published: '2026-12-15'
collected: '2026-12-17'
category: Other
direction: SSD 图向量搜索 · 协同内积估计
tags:
- ANNS
- Graph Vector Search
- SSD
- Inner Product Estimation
- Memory-SSD Cooperative
one_liner: 融合内存点码与 SSD 边码的无偏内积估计，大幅提升图向量搜索 QPS 并降低内存
practical_value: '- 在电商/广告的大规模 embedding 检索场景，若内存受限，可借鉴“短点码常驻内存 + 长边码随 SSD 父记录按需读取”的架构；边码不占常驻内存，却能显著提升候选路由精度。

  - 采用 CoEst 的无偏内积估计与方差/概率界来指导量化码本和融合权重设计，避免凭经验调参，实现码长、召回率、内存之间的可解释折中。

  - 工程实现上，利用多父节点边信息到达后增量 refine 候选优先级，可减少随机 SSD I/O；对 top-K 检索直接带来 QPS 提升与延迟下降，适合推荐/广告的高并发召回服务。

  - 如果现有系统使用 PipeANN 类方案，可参考其无点码模式：在极低内存预算下仍保持 95% recall，适合边缘部署、缓存池或弹性扩缩容场景。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：SSD 图搜索依赖紧凑内存码筛选候选向量，但更长的码能改善路由却增加全库内存开销，形成内存与精度矛盾。

方法关键点：CoSearch 同时利用内存中的点码（point codes）和存储在 SSD 父节点记录中的边码（edge codes），通过 CoEst——一个统一的无偏内积估计器——进行融合。CoEst 提供方差和概率界，指导码本设计与融合策略。搜索过程中，随着边信息从多个父节点陆续到达，CoSearch 在发起 SSD 读取前增量细化候选优先级，从而减少无效 I/O。点码与边码预算独立可调，允许 SSD 信息补偿较短甚至缺失的点码。

关键结果：在 top-100 搜索、95% recall 下，无点码时 CoSearch 的 geometric-mean QPS 约为 PipeANN 的 2 倍，峰值搜索内存降低 60–88%；在标准点码预算匹配时，随机 I/O 比 PipeANN 减少 15–74%。

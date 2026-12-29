---
title: 'The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through
  Embedding Geometry'
title_zh: 嵌入几何视角下理解与缓解语料投毒
authors:
- Matan Ben-Tov
- Yoray Herzberg
- Mahmood Sharif
affiliations:
- Tel Aviv University
arxiv_id: '2612.42831'
url: https://arxiv.org/abs/2612.42831
pdf_url: https://arxiv.org/pdf/2612.42831
published: '2026-12-26'
collected: '2026-12-29'
category: RAG
direction: RAG 检索安全 · 嵌入几何防御
tags:
- corpus poisoning
- embedding geometry
- contrastive fine-tuning
- retrieval robustness
- RAG security
one_liner: 揭示鲁棒检索器嵌入空间的三大几何特征，并提出训练时防御 HEART 重塑几何以抵抗语料投毒
practical_value: '- 评估或选型商品/内容向量检索模型时，可将 **intrinsic dimensionality、uniformity、hubness**
  作为嵌入空间鲁棒性指标，优先选择低维、高均匀、低 hub 的 retriever，提前降低被恶意语料投毒的风险。

  - 若业务允许微调检索模型，可参考 HEART 在对比学习中增加几何正则：约束嵌入空间更均匀、降低 hubness、压缩内在维度；相比后处理过滤，这种方式不增加线上推理延迟，适合对延迟敏感的搜索/RAG
  服务。

  - 对电商搜索中的 SEO spam 或恶意商品描述，与其依赖检索后再过滤/重排，不如把防御前移到训练阶段，直接替换 retriever 权重即可部署，工程侵入性更小。

  - 监控线上向量库健康度时，可定期计算嵌入几何指标，若发现 hubness 上升或均匀性下降，可作为可能被投毒或语料质量劣化的预警信号。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**  
Dense embedding 检索广泛用于语义搜索与 RAG，但易受 corpus poisoning 攻击：攻击者插入恶意段落，使其对大量目标 query 高排名。不同 retriever 的易感性差异很大，原因不明；现有防御多为检索后变换，增加延迟并改变 pipeline。  

**方法关键点**  
作者系统性研究 40 个 retrievers，发现鲁棒嵌入空间通常具备三个几何特征：低 intrinsic dimensionality、高 uniformity、低 hubness。基于此提出 HEART：一种修改对比微调的训练时防御，以重塑嵌入几何朝向这三项属性。  

**关键结果**  
HEART 无需额外部署成本，对良性性能几乎无损害；在多种强力攻击（含自适应攻击）下，均显著降低攻击成功率，无论是单独评估还是端到端 RAG pipeline。HEART 一致优于现有防御以及被改作防御的相关方法。

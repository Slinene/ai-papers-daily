---
title: Consensus-Anchored Expansion for Noise-Resilient Re-ranking
title_zh: 共识锚定扩展的抗噪重排序
authors:
- Nischal Subedi
- Cencheng Shen
affiliations:
- University of Delaware
- Microsoft
arxiv_id: '2612.27849'
url: https://arxiv.org/abs/2612.27849
pdf_url: https://arxiv.org/pdf/2612.27849
published: '2026-12-17'
collected: '2026-12-19'
category: Other
direction: 稀疏稠密共识查询扩展重排序
tags:
- hybrid retrieval
- query expansion
- re-ranking
- sparse-dense consensus
- cross-encoder
- empirical copula
one_liner: AgreRank 利用稀疏-稠密共识锚点进行查询扩展并几何门控，无需额外训练提升重排序精度
practical_value: '- 在电商搜索中，可同时跑 BM25 与向量召回，取两者共同高分商品作为“锚点”，从锚点中抽取扩展词或特征，降低伪相关反馈噪声，尤其适合
  query 短、语义模糊场景。

  - 几何门控可落地为对扩展后 query 向量或候选商品向量做方向相似度约束（如余弦阈值或 VMF 收缩），防止 query expansion 引入不相关类目，并可结合类目/价格等业务属性掩码。

  - 用统计 copula 的联合上尾事件分析各召回通路互补性，只保留高分联合区域的候选，可用于召回融合阶段的剪枝或加权，提升 precision。

  - 无需训练、33M 参数 cross-encoder 即可获得稳健收益，表明优化信号组合比盲目上大模型更划算，适合快速 A/B 验证与在线部署。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：稠密检索存在语义漂移，常召回主题相似但不相关的段落；稀疏检索 BM25 对 False Positive 较稳健但会漏掉改述。两类失败模式互补，相关段落集中在两者都高分的区域，而单一路径置信度不可靠。

**方法关键点**：AgreRank 首先识别稀疏-稠密检索都同意的 anchor documents，然后通过这些已验证锚点扩展 query，再用几何门控抑制扩展后的意图漂移。整个过程不引入额外参数、不需要训练，可与现有 cross-encoder 直接结合。扩展版将共识播种形式化为两个检索器经验 copula 的联合上尾事件，并证明其相关性富集可分解为两个似然比和类别条件依赖比。同时证明用单一检索器选候选池会衰减该检索器在池内的证据强度，解释了 TREC 上富集弱于诊断语料的现象，并讨论了非随机缺失标注下富集上界及与 contaminated-mean 估计、von Mises–Fisher 收缩、forecast combination 的关联。

**关键结果**：在 TREC Deep Learning 2021/2022 上，相同检索与重排模型下，AgreRank 相比 Dense+CE 提升 3.4–5.7%，相比 RRF+CE 提升 3.7–5.6%，使用 33M 参数轻量 cross-encoder 取得 nDCG@10 为 0.706 和 0.627。

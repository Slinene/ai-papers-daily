---
title: 'STOP: Sparse Task-Orthogonal Projections for Controlled Sharing in Multi-Task
  Recommendation'
title_zh: STOP：多任务推荐中通过稀疏任务正交投影实现可控共享
authors:
- Yiming Che
- Rajdeep Arora
- Omid Memarrast
- Ali Yaqoob
- Sinduja Subramaniam
- Evren Korpeoglu
affiliations:
- Walmart Global Tech
arxiv_id: '2612.27439'
url: https://arxiv.org/abs/2612.27439
pdf_url: https://arxiv.org/pdf/2612.27439
published: '2026-12-16'
collected: '2026-12-18'
category: RecSys
direction: 多任务推荐 · 正交子空间与稀疏门控
tags:
- Multi-Task Learning
- Controlled Sharing
- Mixture of Experts
- Orthogonal Projection
- Sparsemax
- Recommender Systems
one_liner: STOP 在 CGC 内用单张 embedding 的正交任务子空间、stop-gradient 与 sparsemax 门控，近零成本控制多任务推荐中的两类梯度干扰
practical_value: '- 多任务电商模型（CTR/CVR/GMV）若出现稀疏目标负迁移，可把 CGC 任务分支输入改成 rank 约束的正交共享/私有子空间投影：用一次
  QR 正交化得到 Qsh/Qp_t，任务 t 读 (Psh+Pp_t)c，共享专家读 u=Psh c+sg((I-Psh)c)。参数量只多不到 1%，但能隔离
  embedding 上的梯度冲突。

  - 门控从 softmax 换 sparsemax，允许高曝光任务给共享专家精确零权重，让稀疏任务独享共享专家。对点击 vs 转化/长尾目标差异大的场景，优先试
  STOP-Sparse；若稀疏门控无收益，退回 STOP-Soft。

  - 工程部署上，训练完可把 Pt 折叠到任务门/专家的首层权重，线上等价于 CGC + sparsemax，不引入额外 embedding lookup 或参数，避免
  STEM 式多表带来的线上内存与多行查询成本。

  - 梯度正交保证只在单层 embedding 输入严格成立；若继续堆叠多层 PLE shared gate，会重新引入跨任务梯度路径。建议单层 STOP，或配合
  PCGrad/CAGrad 等梯度级方法控制更深层共享参数。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
多任务推荐靠共享参数让稀疏任务借用稠密任务信号，但 CGC/PLE 留下两条未控干扰：每个任务通过独立满秩映射读 embedding，梯度碰撞位置完全由训练决定；softmax 门控对共享专家严格正权重，稠密任务始终训练共享专家。STEM 以每任务 embedding 表隔离，但参数随任务数线性膨胀，线上多表查找和同步成本高。STOP 用单张 embedding 表同时收紧这两条路径。

**方法关键点**
- 正交任务子空间：学习单个原始矩阵 W=[Wsh W1...WT] 并 QR 正交化，得到互相正交的 Qsh/Qp_t；任务 t 读 x_t=(Psh+Pp_t)c，共享/私有秩可控。投影等价于约束下游首层权重的行空间，不增加容量。
- 共享专家写回约束：共享专家读 u=Psh c+sg((I-Psh)c)，前向等于 c，反向只经 Psh 写 embedding，梯度不泄漏到私有子空间。
- sparsemax 门控：允许任务给共享专家精确零权重；STOP-Soft 保留 softmax 作对比。
- 线上可折叠投影到首层权重，推理成本与 CGC 相近。

**关键实验**
KuaiRand-1K 上 STOP-Sparse 将 CGC 的 AUCm 从 84.24 提升到 85.13（+0.89），仅 +0.4% 参数；双层 PLE 只 +0.55 且 +18% 参数；STEM 84.89 但参数为 CGC 6.65 倍。QK-Video 上 STOP APm 51.27、AUCm 85.71，优于 CGC +0.10 AUCm。Walmart 工业数据上六项分类指标持平或优于单任务，GMV 回归最接近单任务，七项指标优于 STEM。消融中 sparsemax 单独 +0.53、正交投影单独 +0.50，二者合计 +0.89；共享专家只读 Psh c 明显掉点，stop-gradient 将样本外子空间干扰压到 0。

**最值得记住的一句话**
低秩正交子空间 + stop-gradient 把 embedding 梯度冲突限制在可控共享秩内，稀疏门控允许任务精确退出共享专家，是以近 CGC 成本替代多 embedding 表的可行路径。

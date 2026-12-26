---
title: 'PUCS MinHash: Product-Union Consistent Sampling for Product Jaccard Similarity
  Estimation'
title_zh: 产品并集一致采样：面向乘积 Jaccard 相似度估计的 MinHash
authors:
- Raja Sunkara
- Alima Subedi
- Sankalpa Pokharel
- Sai Yashwanth Rohith Sathinapalli
- Oluwadamilola Durowoju
- Satish Puri
affiliations:
- Missouri University of Science and Technology
arxiv_id: '2612.38366'
url: https://arxiv.org/abs/2612.38366
pdf_url: https://arxiv.org/pdf/2612.38366
published: '2026-12-23'
collected: '2026-12-26'
category: Other
direction: LSH / MinHash 相似度估计
tags:
- MinHash
- Product Jaccard
- LSH
- Approximate Nearest Neighbor
- Consistent Sampling
one_liner: 提出首个估计乘积 Jaccard 指数 Jprod 的 MinHash 方案，碰撞概率严格等于 Jprod
practical_value: '- 若业务中将用户兴趣分布、商品标签权重等实值向量视为独立出现概率，传统 weighted MinHash 收敛到加权 Jaccard（min/max），而
  PUCS 保证碰撞概率等于期望交集/并集形式，更适合概率语义的召回与去重。

  - 可参考其 Poisson race + thinning 实现：每个元素按幅值独立采样到达时间，取最早未丢弃者作为哈希值，工程上可并行化，且二进制输入退化为经典
  MinHash，便于无缝替换现有 MinHash 模块。

  - 集成到 filter-and-refine LSH 流水线时，对 shape-similarity 查询 recall 高于 FAISS-LSH，可作为 ANN
  替代方案，尤其适用于需要高召回且相似度定义为概率共现的场景。

  - 注意适用边界：Jprod 的前提是元素值可解释为独立概率，若向量元素只是普通稠密特征，则乘积 Jaccard 不一定符合业务相似度定义，需先验证指标含义。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

## 动机
Jaccard 相似度是大规模相似搜索的基础，MinHash 是其经典 LSH 族。对实值向量，现有加权 MinHash 估计加权 Jaccard Jwt（元素级 min/max），但许多场景中分数作为独立出现概率，需要乘积 Jaccard 指数 Jprod：期望交集与期望并集之比，见于栅格形状重叠、图像分割 soft Jaccard 等，此前没有 MinHash 方案能估计 Jprod。

## 方法关键点
PUCS 将每个向量元素建模为独立 Poisson race，到达事件按元素幅值进行 thinning，两个对象碰撞当且仅当最早保留到达一致。该设计使碰撞概率严格等于 Jprod：Pr[h(A)=h(B)] = Jprod(A,B)，对任意不同的 A,B∈[0,1]^d 成立；相同输入必然碰撞。二进制输入下 PUCS 退化为经典 MinHash。同时证明 1−Jprod 满足三角不等式，保证 LSH 的有效性。

## 关键结果
在地理空间多边形向量与化学信息学指纹上，PUCS 对 Jprod 估计误差低；地理空间向量上达到目标精度所需 signature 长度比现有加权 MinHash 基线更短；集成到 filter-and-refine LSH 系统后，shape-similarity 查询召回率高于 FAISS-LSH。

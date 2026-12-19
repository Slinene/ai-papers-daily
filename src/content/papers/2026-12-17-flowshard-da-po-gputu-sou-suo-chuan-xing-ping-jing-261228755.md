---
title: 'FlowShard: Breaking Serialization Bottlenecks in GPU Graph-Based Search'
title_zh: FlowShard：打破GPU图搜索串行瓶颈
authors:
- Kejing Lu
- Yusuke Matsui
- Yoshiharu Ishikawa
- Chuan Xiao
- Jianbin Qin
affiliations:
- University of Yamanashi
- University of Tokyo
- Nagoya University
- Osaka University
- Shenzhen University
arxiv_id: '2612.28755'
url: https://arxiv.org/abs/2612.28755
pdf_url: https://arxiv.org/pdf/2612.28755
published: '2026-12-17'
collected: '2026-12-19'
category: Other
direction: GPU向量检索加速 · 图搜索系统优化
tags:
- ANNS
- GPU
- Graph-based Search
- CUDA
- Serialization Bottleneck
- Vector Retrieval
one_liner: 提出CTA内warp分片候选流架构，消除GPU图搜索visited状态与有序frontier的串行瓶颈，高召回下显著加速ANNS
practical_value: '- 在高召回（如0.98）的GPU向量召回场景中，性能瓶颈往往不是距离计算，而是候选状态管理和有序frontier维护；自研召回引擎时可借鉴FlowShard将visited
  claim前移做flow control，减少无效原子操作和锁竞争。

  - 将集中式ordered frontier拆成多个短分段active/deferred windows，由warp shard和lane拥有独立状态路径，可显著提升CTA内并行度，适合大批量query、高QPS的搜索推荐召回服务。

  - 对于已有CAGRA/Jasper等GPU图索引，工程上可评估FlowShard的warp-sharded候选流是否易于集成，优先在需要最高吞吐的高召回档位替换或优化搜索内核。

  - 注意该工作属于底层CUDA系统优化，迁移到业务需要较强的GPU工程能力；可先通过开源代码基准测试验证收益，再决定是否投入自研改造。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：GPU图-based ANNS的邻居扩展与距离计算已有大量并行，但每条查询的搜索循环受限于有状态候选管理。候选必须先写query-local visited状态，进入有序frontier的过程又需要串行更新，传统距离中心并行无法解决。

方法：FlowShard提出CTA-local warp-sharded候选流架构。在visited claiming之前先做warp-parallel flow control测试，只让部分候选进入状态路径；将集中式有序frontier拆成多个active/deferred window的短分段插入路径，由warp shard和lane拥有独立状态路径。同一query CTA内执行warp并行流控、均衡的exact距离计算和shard-local frontier维护。

结果：在RTX PRO 6000上8个数据集，0.98 recall下FlowShard比CAGRA与Jasper中较优者最高快6.6×，k=10与k=100的几何平均加速2.7×（在双方都能达到该recall的数据集上）。A100上k=100高召回几何平均加速2.5×。代码开源。

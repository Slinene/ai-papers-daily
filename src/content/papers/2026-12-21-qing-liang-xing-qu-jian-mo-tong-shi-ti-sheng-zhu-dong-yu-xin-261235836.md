---
title: Improving Both Active and New Shopping Mission Engagement with Lightweight
  Interest Modeling
title_zh: 轻量兴趣建模同时提升主动与新购物任务参与度
authors:
- Hao Xu
- Siyun Wang
- Yuqing Pan
- Harshal Chaudhari
- Kailin Weng
affiliations:
- Etsy Inc.
arxiv_id: '2612.35836'
url: https://arxiv.org/abs/2612.35836
pdf_url: https://arxiv.org/pdf/2612.35836
published: '2026-12-21'
collected: '2026-12-23'
category: RecSys
direction: 轻量兴趣建模 · 电商多任务排序
tags:
- Interest Network
- Multi-Task Learning
- E-commerce Ranking
- DIN
- Temporal Attention
- Lightweight
one_liner: 提出MINT模型，以低开销多兴趣与时间注意力在电商推荐中同时提升主动与新购物任务指标
practical_value: '- **任务拆解与门控**：将点击任务按 active/new mission 拆分，训练时用 if-else gate 选择性计算
  loss，推理时融合校准后的分数，可显著提升新品类探索而基本不伤主任务。适用于有发现流和冷启动场景的电商/广告推荐。

  - **低开销时序兴趣建模**：放弃 RNN/Transformer，改用 recency embedding + MLP-based multi-head attention，对每个历史行为的时间差做分桶嵌入并参与
  attention 计算，在不增加服务复杂度的前提下捕捉兴趣演化。

  - **异构行为并行塔**：对 clicks/favorites/searches/carts/purchases 分别建独立的 attention 塔，再拼接输出，能区分不同行为对兴趣表征的贡献；工程上便于并行计算，适合大规模线上排序。

  - **Taxonomy-level 多兴趣表征**：在类目层级做多兴趣向量，每个 head 独立聚合，可自然支持“当前逛的类目”和“可能感兴趣的新类目”的双目标；相比
  item-level 兴趣，类目粒度更稳定且可解释。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
在发现流（如首页 Feed）上，电商排名既要承接用户当前正在逛的类目（active mission），也要推荐用户近期未交互但可能感兴趣的类目（new mission），以提升长期 LTV。现有方案倾向使用复杂序列模型（DIEN、SIM、Transformer）建模兴趣演化，但高延迟与算力成本限制了大规模落地。同时，大多数兴趣网络只优化整体点击，未显式区分新旧购物任务。

## 方法关键点
- 基于 DIN 的轻量改造，不引入 RNN/自回归结构。
- 四要素：
  1. **Taxonomy-level multi-head interest**：在商品类目粒度计算 H 个独立 attention，每个 head 做 attention-weighted pooling，得到多个兴趣向量，捕获用户多样兴趣。
  2. **Recency embedding**：把交互时间差分桶学习嵌入，拼接到每个历史行为表示中，参与 attention 计算，使近/远期行为贡献被区分。
  3. **Parallel heterogeneous interest towers**：对 clicks、favorites、searches、carts、purchases 五类行为分别建塔，并行计算后拼接，区分不同行为对兴趣的贡献。
  4. **Gated mission-aware tasks**：将点击任务拆成 active click 和 new mission click 两个塔，训练时根据候选类目是否在用户近 90 天有交互用 if-else gate 选择性激活损失，同时联合优化 favorite、cart、purchase 三个后链路任务；推理时用加权和融合。

## 关键实验
- 数据：Etsy 移动端 HomeFeed 28 天训练，最后一天做验证；离线评估用次日留存数据测 NDCG@10。
- 对比模型：生产 baseline（wide&deep + last-N interaction）、DIN 4-task、DIN 5-task（拆分 mission）、DIEN、DMIN、双向/单向 Transformer。
- 离线结果：MINT 总体 NDCG@10 相对 baseline +2.75%，优于所有对比模型；其中 new mission click +7.24%，active mission click +2.21%，cart +2.25%。消融显示去掉 multi-head 后整体增益降至 +1.61%，去掉 recency 降至 +2.04%，验证了多兴趣与时间信息的重要性。
- 在线 A/B（7 天，用户 ID 分流）：MINT 使 active engaged click 用户比例 +3.95%，new mission engaged click +4.16%，high purchase-intent click +4.55%，listing favorite +1.92%；购买指标 +0.57% 但不显著。服务延迟中位数 38.3ms vs 37.9ms，成本与 baseline 相当。

## 最值得记住的一句话
在电商发现流上，不需要复杂序列模型，用 taxonomy-level 多兴趣 + recency embedding + mission-gated 多任务即可同时提升新旧购物任务指标，且保持低延迟。

---
title: Evaluating and Improving Search Relevance in Two-sided Marketplaces with Human-Aligned
  Multimodal LLMs
title_zh: 用人类对齐的多模态 LLM 评估并提升双边市场搜索相关性
authors:
- David Blincoe
- Oriane Cavrois
- Yuqing Zhang
- Orson Adams
- Susan Liu
- Congzhe Su
affiliations:
- Etsy, Inc.
arxiv_id: '2612.22527'
url: https://arxiv.org/abs/2612.22527
pdf_url: https://arxiv.org/pdf/2612.22527
published: '2026-12-14'
collected: '2026-12-17'
category: RecSys
direction: 搜索相关性 · LLM 标注蒸馏
tags:
- e-commerce search
- LLM annotation
- multimodal relevance
- knowledge distillation
- three-tower
- online A-B
one_liner: 将对齐专家判断的多模态 LLM 标注蒸馏到三塔轻量学生，在线检索过滤与排序带来显著商业收益
practical_value: '- LLM 标注相关性时，few-shot 专家样例 + 固定多步 CoT（先拆 query 需求方面，再对照商品特征判断）+
  self-consistency 投票，宏 F1 从 0.709 提升到 0.730，尤其改善 partially relevant 和 irrelevant
  判别；可直接把结构化 rationale 和多数投票嵌入内部相关性/意图标注管线，作为大规模伪标签来源。

  - 图片和扩展文本不是可有可无：teacher 去掉图片宏 F1 降 3.4 点，LLM annotator 去掉图片降 1.4 点，收益集中在边界/不相关类别。业务上若有商品图，应把图像描述或
  embedding 作为一等特征进 relevance 模型，而不是仅用文本。

  - 在线低延迟下可采用“离线融合、在线轻交互”三塔架构：listing-image cross-attention 放离线预计算并缓存融合 listing embedding，在线只跑
  query tower + Hadamard + MLP，p90 <25ms，支撑 60K rps。该模式可复用到搜索候选过滤/粗排，尤其是逐请求大量打分的场景。

  - 两阶段蒸馏实用：先在 LLM 标注硬标签上 CE，再在 teacher 软分布上 KL，配合 rationale 辅助监督，能提升小模型边界分类；但注意 teacher-proxy
  指标可能掩盖人类相关性提升，最终要拿人类标注 gold set 和线上 A/B 行为指标做校准。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**

电商搜索相关性不能只靠点击/购买等 engagement 信号：它们稀疏、延迟、偏向热门或曝光高的商品，容易把流行度误当语义相关性。在 Etsy 这类创意手工市场，相关性还高度主观且依赖图片风格、材质、主题等视觉信息，人工标注成本高、一致性有限，因此需要一条可扩展的语义相关性建模链路。

**方法关键点**

- **对齐 LLM annotator**：基于 OpenAI o3，使用 LangGraph；输入 20 个专家 curated few-shot 样例 + 四步 CoT（理解意图→列举需求方面→刻画商品同方面→按匹配规则给标签）+ self-consistency 多数投票；同时提供主图和扩展文本（描述、tags、评论），输出三分类标签（Relevant / Partially Relevant / Irrelevant）及 rationale。
- **离线 teacher**：Qwen3-VL-4B 多模态骨干，训练数据数十万 query-listing 对（由 annotator 标注），图片编码为 100–150 visual tokens；采用 post-label rationale 监督：训练时生成 rationale 再生成标签，推理只解码第一个 token 得标签，rationale 仅作辅助监督。
- **在线 student**：三塔 DistilBERT（query / listing metadata / image signals）。listing 与 image tower 先做 cross-attention 融合，再与 query embedding 做 Hadamard product，接两层 MLP 输出三分类。listing 侧特征离线预计算并缓存，在线只执行 query tower 和轻量交互。
- **训练与部署**：两阶段蒸馏——先在 LLM 标注数据上 CE，再在 teacher 软分布上 KL（百万级 query-listing 对），并对不相关类做类别加权；线上 p90 推理 <25 ms，端到端 <250 ms，约 60K rps，使用约 100 张 T4。

**关键实验**

人工黄金集 1,792 对（Krippendorff’s alpha 0.63–0.72）。宏 F1：LLM annotator 0.730、teacher 0.714、student 0.691。消融显示：self-consistency 提升宏 F1 0.709→0.730；teacher 加图片 0.690→0.714；rationale 监督 0.696→0.714；student 加 image tower 宏 F1 +0.9；cross-attention+Hadamard 优于 pairwise fusion（0.691 vs 0.668）。线上 A/B：检索过滤使无关商品相对减少美国 7.2%、国际 11%、Ads 首页 17%，Ads CVR +0.67%；作为排序特征时 GMS +0.45%（p=0.024）、Ads CVR +0.47%（p=0.018），其他平台护栏指标中性或正向。

**最值得记住的一句话**

在主观、多模态的电商搜索中，把 LLM 先与专家判断对齐，再经由“标注器→教师→低延迟学生”的蒸馏链路部署，能把语义相关性增益转化为可观的转化与 GMV 提升；其中视觉信息与 rationale 监督对边界/不相关判别尤其重要。

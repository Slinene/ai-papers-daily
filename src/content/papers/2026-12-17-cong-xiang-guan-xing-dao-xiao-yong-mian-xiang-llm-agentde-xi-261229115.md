---
title: 'From Relevance to Utility: Yuanbao Search for LLM Agents'
title_zh: 从相关性到效用：面向LLM Agent的元宝搜索系统
authors:
- Yu Lu
- Lixin Zou
- Jane Xi
- Kailin Jiang
- Haiming Xu
- Dujun Qing
- Yangqi Chen
- Hui Xu
- Qiaolin Xia
- Yi Zhang
affiliations:
- Tencent Inc.
- Wuhan University
arxiv_id: '2612.29115'
url: https://arxiv.org/abs/2612.29115
pdf_url: https://arxiv.org/pdf/2612.29115
published: '2026-12-17'
collected: '2026-12-18'
category: RAG
direction: LLM Agent搜索·效用对齐检索排序选择
tags:
- LLM Agent Search
- Utility Alignment
- Query-Specific Rubric
- Gist Compression
- Retrieval-Ranking-Selection
- Distillation
one_liner: 以Query-Specific Rubric统一检索排序选择的效用信号，结合Gist压缩在预算内提升Agent搜索答案质量11.3%
practical_value: '- 构建 Query-Specific Rubric 做统一效用监督：在电商搜索或推荐理由生成中，可先用多个 LLM 从答案中提取需求维度，再细化为原子可验证条件，用同一份
  rubric 同时标注单文档效用和集合效用，替换单纯点击/相关性标签，让检索、排序、选择对齐最终生成质量。

  - 文档级 Labeler 的低成本评分：以少量 judge 标注蒸馏轻量模型，再用 query-grouped RL 做组内排序感知微调；奖励设计中的 relative
  span ranking reward 和根据 query 内 utility 分离度自适应融合排名/准确度奖励，可直接迁移到电商 query 理解或商品打分模型。

  - 长文本 LLM 排序的 Gist 压缩 + 层级 KV 复用：将商品详情页或长文档离线压缩为 segment-level Gist memory，冻结后复用，排序模型更新无需重新编码；按相邻层组共享
  KV 表示进一步降低存储，适合在线重排长文本且保持质量。

  - 集合选择用离线 teacher 蒸馏在线 selector：为 LLM Agent 提供一组紧凑证据/商品时，先用 rubric-conditioned evaluator
  训练能考虑冗余和冲突的 teacher，再蒸馏到轻量在线模型，解决固定 top-k 截断不考虑集合内交互的问题。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**  
网页搜索正从人类浏览转向 LLM Agent 消费。Agent 无法丢弃接收的文档，必须在固定上下文和推理预算内基于证据回答，因此答案质量不仅取决于单文档相关性，还取决于证据集整体的覆盖、权威、新鲜、冲突与冗余。传统搜索优化人类相关性和互动信号，与下游 LLM 生成的效用不一致；同时 LLM 排序和选择成本随文档长度与候选数增长，在线服务受限于延迟和内存。  

**方法关键点**  
- **Query-Specific Rubric**：粗到细两阶段生成。粗阶段由多个 LLM 从答案中提取需求维度并加权；细阶段细化为原子可验证子标准，并定义文档效用与集合效用。文档效用包含覆盖度（essential cap）、权威 bonus、新鲜度 multiplier、质量 veto；集合效用为合格覆盖减去冲突和冗余惩罚，再应用 essential cap。  
- **文档级 Labeler**：用 rubric-conditioned judge 标注少量 pair，蒸馏出轻量模型，预测连续效用及四个辅助字段。SFT 后加入 query-grouped RL（GRPO），奖励含 relative span ranking reward、加权 MAE accuracy reward 和格式 reward，并自适应融合。  
- **检索**：Qwen3-Embedding 双编码器，单向量全库召回，多向量精排合并池；utility-weighted InfoNCE、pairwise margin 和 distillation KL 对齐效用。  
- **排序 FineGist**：将文档分段压缩为 segment-level Gist memory，段间 cross-segment attention，离线计算冻结复用；层级 KV 重用减少存储；Qwen3-4B 五头多任务训练。  
- **选择 Gist Selector**：每个候选压缩为 4 个 gist tokens，联合比较 top50 候选；离线 teacher 通过 SFT+ATO 由 Rubric-Conditioned Evaluator 训练，再蒸馏到在线 selector。  

**关键结果**  
部署在腾讯元宝搜索，端到端答案质量较在线生产 baseline 提升 **11.30%**；组件研究验证 rubric、labeler、检索、排序、选择的有效性，压缩排序接近未压缩上限。  

**最值得记住的一句话**  
用一份 Query-Specific Rubric 统一检索/排序/选择的效用标签，并以 Gist 压缩在在线预算内完成长文档排序和集合选择，是 Agent 搜索从相关性迈向效用的关键。

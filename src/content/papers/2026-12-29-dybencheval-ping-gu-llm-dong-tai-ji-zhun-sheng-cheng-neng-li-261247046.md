---
title: 'DyBenchEval: A Comprehensive Evaluation Suite for Measuring LLM-as-Dynamic-Benchmarker'
title_zh: DyBenchEval：评估 LLM 动态基准生成能力的综合评测套件
authors:
- Pei Ke
- Jingye Wang
- Maolin Sun
- Lan Wang
- Haitao Peng
- Bosi Wen
- Enping Hu
- Ruyi Luo
- Minlie Huang
- Ke Qin
affiliations:
- Laboratory of Intelligent Collaborative Computing, University of Electronic Science
  and Technology of China
- Ubiquitous Intelligence and Trusted Services Key Laboratory of Sichuan Province
- The Conversational Artificial Intelligence (CoAI) Group, Tsinghua University
arxiv_id: '2612.47046'
url: https://arxiv.org/abs/2612.47046
pdf_url: https://arxiv.org/pdf/2612.47046
published: '2026-12-29'
collected: '2026-12-30'
category: Eval
direction: LLM 评估 · 动态基准生成
tags:
- dynamic benchmarking
- LLM evaluation
- data augmentation
- benchmark suite
- question generation
one_liner: 提出 DyBenchEval 评测套件，跨4领域7任务系统评估 LLM 作为动态基准生成器的质量与缺陷
practical_value: '- 评估 LLM 生成评估样本时，把 coherence、correctness、diversity 拆成三个维度，并同时衡量生成的问题、答案及二者关系，可迁移到电商搜索/推荐场景中做
  LLM 生成 query、商品描述或评测样本的质量控制，避免只看单一指标。

  - cross data filling 利用领域/任务相似度做数据增强，适合少样本或新业务冷启动阶段扩充评测集/训练集；可借鉴其相似度约束保证增强数据不偏离原分布。

  - 若团队用 LLM 自动生成评测集或模拟用户 query，建议先用 DyBenchEval 类框架对候选 LLM 做基准能力测试再选型，降低上线后因生成质量不稳定带来的风险。

  - 动态基准的核心是防数据污染，业务中模型更新频繁、线上数据分布漂移，可借鉴动态生成评估样本的思路，定期重新生成评测集以保持评估有效性。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：静态基准存在数据污染风险，动态基准虽被提出但缺少统一对比范式，研究者难以针对特定领域和任务选择 LLM 作为动态基准生成器。

方法：提出 DyBenchEval 评测套件，包含覆盖 4 个领域、7 个任务的种子数据集和多方面评估指标。采用 cross data filling 方法进行高质量数据增强，利用领域/任务级相似度缓解数据稀缺问题。自动指标同时衡量 LLM 生成评估样本的 coherence、correctness 和 diversity，并分别考察生成问题与答案的质量以及二者关系。实验覆盖 11 个主流闭源与开源 LLM。

关键结果：实验显示这些 LLM 在跨领域、跨任务的动态基准生成上普遍存在缺陷，说明当前 LLM-as-Dynamic-Benchmarker 能力尚不成熟；DyBenchEval 可作为统一评测工具，为模型选择与后续改进提供依据。

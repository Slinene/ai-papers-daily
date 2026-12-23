---
title: 'Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality'
title_zh: 隐藏正样本：代码检索基准为何低估模型质量
authors:
- Maria Ivanova
- Vitaly Kadulin
- Dmitrii Babaev
affiliations:
- YSDA, Applied AI Institute
- GigaCode Research Center
arxiv_id: '2612.33656'
url: https://arxiv.org/abs/2612.33656
pdf_url: https://arxiv.org/pdf/2612.33656
published: '2026-12-19'
collected: '2026-12-23'
category: Eval
direction: 检索评估偏差 + 数据构造
tags:
- code retrieval
- text-code embeddings
- LLM-as-judge
- contrastive learning
- hidden positives
- dataset construction
one_liner: 审计发现代码检索基准大量有效实现被误标为负样本，提出统一 LLM 评估协议并构建 MegaCode 数据集训练 embedding 模型，0.5B
  模型超越 8B 基线
practical_value: '- **评估协议可迁移到模糊相关性场景**：电商搜索/推荐中，点击和转化之外的曝光未必是负样本，现有离线指标同样存在 hidden
  positives 问题。可借鉴用固定 prompt 的 LLM judge 对 top-K 候选重标注，统一语义相关性标准，避免不同标注口径导致模型对比失真。

  - **LLM-supervised reranker 构造大规模正样本对**：业务中人工标注 query-doc 或 item-item 语义相似度成本高，可用较小
  LLM 对候选做相关性判断，筛选出高质量正例，扩充训练数据。尤其适合 QueryRec 中的 query-商品语义对齐、内容推荐中的 item 相似度等任务。

  - **对比学习训练时引入 LLM 挖掘的 hard positives**：不仅依赖 in-batch negatives，而是用 LLM 判定“语义相关但表面不同”的样本作为正例，能提升
  embedding 模型的泛化与排序质量，适合商品标题-图片、query-落地页等跨模态表征学习。

  - **统一评测协议用于内部模型 benchmark**：在迭代 embedding/召回模型时，固定一套 LLM judge 评估标准，比分别看各业务标注更稳定，能更真实反映模型相对提升，避免“假负样本”导致上线误判。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：代码检索基准通常把未标注为 gold 的候选一律视为负样本，但其中大量是语义等价或有效的替代实现。作者对 6 个基准、11,861 个 query-code pairs 审计发现，GPT-5.4 判定为相关但不在原正例中的比例高达 58.9%–92.6%，导致模型效果被系统性低估，跨模型比较不稳定。

**方法**：评估端提出统一协议——对每个模型 top-10 检索结果，使用同一 LLM judge 在固定 prompt 下重新标注相关性，替代异构的人工标注协议。训练端用较小 LLM-supervised reranker 构造 MegaCode，这是目前最大的语义 curated 代码搜索数据集，含 193M 正 (text, code) 对，规模比以往 curated 语料大一个数量级。在此数据上用对比学习训练 0.5B–7B 四个尺度的 embedding 模型。

**结果**：在统一 LLM-judged 评估下，0.5B fine-tuned 模型平均 MRR@10 超过此前参数规模达 8B 的开源代码检索 embedding 模型；7B 模型比最强基线高 4.6 个点。

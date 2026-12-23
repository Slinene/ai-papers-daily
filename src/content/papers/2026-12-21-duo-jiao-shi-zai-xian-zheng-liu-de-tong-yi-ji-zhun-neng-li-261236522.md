---
title: Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability
  Consolidation
title_zh: 多教师在线蒸馏的统一基准：能力整合与实用差异
authors:
- Linhao Zhong
- Huanyi Zheng
- Liyang Li
- Xuehao Wang
- Duochao Shi
- Haokai Zhang
- Jiuhe Shu
- Xiaoman Li
- Hao Chen
- Jingdong Chen
affiliations:
- Zhejiang University
- Ant Group
arxiv_id: '2612.36522'
url: https://arxiv.org/abs/2612.36522
pdf_url: https://arxiv.org/pdf/2612.36522
published: '2026-12-21'
collected: '2026-12-23'
category: Training
direction: 多教师在线蒸馏基准
tags:
- MOPD
- on-policy distillation
- LLM post-training
- benchmark
- multi-teacher distillation
one_liner: 统一基准多教师在线蒸馏，发现标准OPD基线已接近教师组合，差异主要在收敛、稳定性与多轮Agent任务
practical_value: '- 在业务里做多领域能力整合时，基础 MOPD 用 OPD Sampled 或 Student Top-K 往往已经够用，不必优先上复杂的全教师动态路由，能显著省
  TPU/GPU 成本。

  - 评估蒸馏效果不要只看单轮 benchmark 最终分，要同时监控收敛曲线、训练中途的跨域回落和算力成本，否则可能选到稳定性差的方法。

  - 如果有多轮 Agent 场景（如购物助手、搜索交互），务必单独评估 ALFWorld/WebShop/Search-QA 这类 agentic 任务，单轮指令跟随分数会掩盖严重的行动格式崩溃和候选支持不匹配问题。

  - 无标签的全教师加权路由在 agentic 任务上容易因域稀释或校准漂移而失效，业务上更稳妥的做法是域匹配教师蒸馏，或在引入路由时加入域标签和在线校准。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**
工业界主流 LLM 后训练广泛用多教师 on-policy distillation（MOPD）把多个领域专家模型整合进一个学生模型，但学术研究 83.7% 仍集中在单教师设置，已有 MOPD 研究又因教师、数据、评估协议不统一而难以比较。DeepSeek-V4、Kimi K3、Nemotron 3 Ultra 等前沿系统对最优目标的结论甚至相互冲突。

**方法关键点**
- 统一协议：6 个领域（数学、代码、指令跟随、ALFWorld、WebShop、Search-QA），6 个冻结 GRPO 教师，学生为 Qwen3.5 2B/4B/9B。
- 10 种方法三类：3 个标准 OPD 基线（Sampled、Student Top-K、Teacher Top-K）；4 个单教师 OPD 方法移植到 MOPD（ExOPD、EOPD、AOPD、vOPD）；3 个专用 MOPD 方法（Latent-MOPD、MOPD-Router、TrustMOPD）。
- 训练 300 步，每域 50 步，32 任务/步，温度 1.0，候选 K=32，AdamW lr 1e-6，任务流完全一致。
- 14 个评估基准，450 次检查点评估，总计 12,915.4 TPU-hours。

**关键结果**
- 最终精度上，标准 OPD 基线已逼近教师组合参考：三尺度平均 OPD Student Top-K 64.52、OPD Sampled 64.45，教师组合 64.68，复杂方法没有一致优势。
- 2B 学生从 31.51 提升到 52.55（教师 52.44）；4B 53.58→70.36（教师 69.50）；9B 59.28→72.30（教师 72.11）。
- 单轮 benchmark 各方法仅差 0.26 个百分点，但多轮 agentic 任务差距拉大到 16.10 个百分点，出现 WebShop 行动格式崩溃、Search-QA 候选支持不匹配、ExOPD 在 9B ALFWorld 上的外推动态漂移。
- 全教师路由方法训练成本是 OPD Sampled 的 1.27–1.94 倍，同等算力预算下完成步数更少，表现反而落后。

**最值得记住的一句话**
在多教师整合中，简单且域匹配教师的标准 OPD 已接近最终精度上限，后续改进应聚焦收敛速度、跨域稳定性、多轮 agentic 可靠性和算力成本，而不是继续压单轮最终分数。

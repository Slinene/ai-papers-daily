---
title: 'Overview of the NTCIR-19 R2C2 (RAG Responses: Confident and Correct?) Task'
title_zh: NTCIR-19 R2C2：RAG 响应置信度与正确性评估任务概览
authors:
- Sijie Tao
- Hanpei Fang
- Atsuya Ishikawa
- Nuo Chen
- Ziliang Zhao
- Yujia Zhou
- Young-In Song
- Tetsuya Sakai
affiliations:
- National Institute of Informatics
- Waseda University
- The Hong Kong Polytechnic University
- Renmin University of China
- Tsinghua University
arxiv_id: '2612.38304'
url: https://arxiv.org/abs/2612.38304
pdf_url: https://arxiv.org/pdf/2612.38304
published: '2026-12-23'
collected: '2026-12-28'
category: Eval
direction: RAG 置信度校准评测
tags:
- RAG
- Confidence Estimation
- Evaluation
- NTCIR
- Calibration
one_liner: 新评测任务 R2C2 量化 RAG 回答的置信度校准，惩罚过度自信与不自信
practical_value: '- 在电商客服、Agent 问答等场景中，对 RAG 答案输出置信度时可参考 modesty 概念：不仅惩罚错误高置信（overconfidence），也惩罚正确低置信（underconfidence），有助于设计更合理的置信度校准损失或准入阈值。

  - 评测任务拆成 PR（Passage Retrieval）和 AC（Answering with Confidence）两个子任务，可迁移到业务诊断流程：先单独评估检索召回质量，再联合评估生成答案与置信度，定位是检索问题还是生成/校准问题。

  - AC 子任务允许使用其他团队的 PR runs，体现检索器与生成-置信度模块的解耦；工程上可把底层检索器替换为更优版本而不必重新训练置信度模块，降低迭代成本。

  - 主要学术贡献是提供统一基准，业务可借鉴点有限；但其中对置信度校准的评估方式可作为生成式推荐/Agent 回答可信度的评估框架参考。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**  
RAG 系统在对话搜索、问答等场景中广泛使用，但返回答案是否可信、置信度分数是否校准缺乏统一评估。NTCIR-19 R2C2 作为 pilot task，旨在评估 RAG 响应的置信度质量，特别关注“modesty”：既惩罚错误答案给出高置信（过度自信），也惩罚正确答案给出低置信（不自信），从而推动更可靠的搜索与问答体验。

**方法关键点**  
任务分为两个子任务：
- **PR（Passage Retrieval）**：单独评估检索阶段返回相关段落的能力。
- **AC（Answering with Confidence）**：在检索结果基础上生成答案并输出置信度分数；允许 AC 参与者利用其他团队提交的 PR runs，体现检索与生成-置信度模块的解耦。

评估核心是置信度校准，而非单纯答案正确率，强调“confident and correct”的一致性。

**关键结果**  
共 8 个团队参与，覆盖 7 个国家，收到 22 个 PR runs 和 25 个 AC runs 用于官方评测。论文作为任务概览，主要描述设计与参与情况，未报告具体团队分数或排名，属于新基准的探索性建立阶段。

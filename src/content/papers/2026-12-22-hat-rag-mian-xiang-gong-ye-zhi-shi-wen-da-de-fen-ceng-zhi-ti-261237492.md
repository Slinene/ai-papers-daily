---
title: 'HAT-RAG: A Hierarchical Agentic Retrieval-Augmented Generation Framework for
  Reliable Industrial Knowledge Question Answering'
title_zh: HAT-RAG：面向工业知识问答的分层智能体检索增强生成框架
authors:
- Hanqi Su
- Chenrui Fan
- Jay Lee
affiliations:
- University of Maryland, College Park
arxiv_id: '2612.37492'
url: https://arxiv.org/abs/2612.37492
pdf_url: https://arxiv.org/pdf/2612.37492
published: '2026-12-22'
collected: '2026-12-23'
category: RAG
direction: Agentic RAG 工业知识问答
tags:
- RAG
- Agentic AI
- Industrial QA
- LLM
- Retrieval
one_liner: 用四个专业化 LLM agent 组成分层 RAG，实现文档组织、查询理解、粗到细检索与跨文档证据验证
practical_value: '- **多 Agent 协同的知识库构建与检索流程可复制**：将文档组织、查询理解、召回、精排与答案验证拆成不同 LLM agent，适合电商商品知识库、客服问答、内部
  SOP 问答等场景的快速冷启动，无需微调模型。

  - **粗到细过滤 + 跨文档证据积累可迁移到搜索/推荐**：在商品搜索的召回→粗排→精排链路中引入类似的多级过滤，并用 cross-document evidence
  accumulation 处理多源商品参数不一致、政策冲突等问题。

  - **LLM 驱动的 benchmark 生成 + human-in-the-loop 精炼**：用于自动生成评测集并人工修正，能低成本评估 RAG/问答系统的准确率、覆盖度与幻觉风险，适合业务侧持续回归测试。

  - **Researcher agent 的迭代搜索与验证机制**：在电商导购、Agent 选品等需要多跳推理和证据核验的任务中，可借鉴其“搜索→验证→补充证据→再合成”的循环，降低大模型幻觉。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：工业工程师查阅技术文档耗时且依赖专家经验，LLM 在专业查询上表现差、无法访问私有知识且易幻觉。需要一种无需训练即可组织异构文档并提供可验证答案的工业 QA 系统。

**方法关键点**：HAT-RAG 将非结构化文档集合转化为可查询知识库，协调四个专门 LLM agent：一个负责文档组织与知识库构建，一个负责查询理解与改写，一个通过粗到细过滤检索相关片段，一个 Researcher agent 通过迭代推理和跨文档证据积累合成并验证答案。整体无需微调，可迁移到不同工业领域。此外，构建了一套 LLM 驱动的 benchmark 生成管线，自动生成 QA 对并由人工精炼。

**关键结果**：在两个互补基准 IndustrialQA（覆盖多种工业系统）和 BioPrintQA（3D 生物打印）上，HAT-RAG 分别达到 96.00% 和 87.65% 的准确率，以及 97.06% 和 92.25% 的精确率，均优于现有 RAG baseline。

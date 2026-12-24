---
title: When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing
  Evidence Gathering and Precedent Search
title_zh: 符号结构何时有助于会议档案检索：比较证据收集与先例搜索
authors:
- Takumi Yamaguchi
- Kazuki Takasan
- Daisuke Hashimoto
affiliations:
- Woven by Toyota, Inc.
arxiv_id: '2612.38552'
url: https://arxiv.org/abs/2612.38552
pdf_url: https://arxiv.org/pdf/2612.38552
published: '2026-12-23'
collected: '2026-12-24'
category: RAG
direction: RAG 结构化记忆检索权衡
tags:
- RAG
- Neuro-symbolic
- Dense Retrieval
- Meeting Archives
- Schema
- Precedent Search
one_liner: 在会议档案中，STAR 类型化 schema 能提升先例检索 Recall@1，但广泛证据收集仍是非结构化摘要更优
practical_value: '- 对客服对话/会议记录等时序语料，若业务查询常需「类似历史任务如何执行」这类先例搜索，可引入固定 schema（如 STAR）并在写入时分别提取
  S/T 概念标签；类型化标签能显著提升 Rec@1。

  - 广泛证据收集或宽泛总结类查询不必强制结构化：非结构化摘要配合 dense retrieval 在大 top-k 预算下更强，且省去额外 LLM 提取成本；BM25/混合检索并未改变这一结论。

  - 工程上可采用 Schema-Fixed, Content-Open 折中：固定类型边界避免开放信息抽取的复杂度，但内容开放不限制实体类别。若查询目标仅针对少数字段（如
  S 和 T），只提取这些字段的标签即可，降低推理成本。

  - 标签与字段必须严格对齐：交换 S/T 对齐会明显降低检索效果，说明结构化 schema 的语义一致性对下游 RAG 质量至关重要。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

**动机**：会议档案在企业决策支持中有两种检索需求：一是跨会议收集广泛证据，二是仅依据当前情境与任务寻找历史先例。现有非结构化摘要将上下文、行动、结果混合进单一向量，可能模糊查询与特定情节部分的对齐；开放实体-关系图虽结构化但抽取与 LLM 成本高，且缺乏固定类型边界。

**方法关键点**：提出 Schema-Fixed, Content-Open 的神经符号情景记忆，将每个 episode 结构化到 STAR 四类字段：Situation(S)、Task(T)、Action(A)、Result(R)。写入时分别从 S 和 T 提取 STAR 类型概念标签，形成 utterance-grounded 的结构化表示。在 55 个 ICSI 会议、共 1,145 个 episodes 上构建两个 within-series 密集检索基准，比较非结构化摘要、STAR 类型化标签及其组合在不同检索预算下的表现。

**关键结果**：广泛证据收集任务中，非结构化摘要在最大检索预算下密集检索的 criterion recall 最高，且 BM25 与混合搜索无额外优势；先例检索探索中，episode 文本 + STAR S/T 标签的组合获得最高的 Recall@1，STAR S,T 标签显著优于未类型化摘要标签，交换 S/T 对齐则下降 Recall@1。表明类型化 schema 针对特定情节部分的查询最有效，而非结构化文本仍是广泛密集证据检索的强默认。文章还给出了企业用例与初步专家评估。

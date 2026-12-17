---
title: 'YuHeng: Benchmarking Implicit Multimodal Safety in Chinese High-Context Communication'
title_zh: YuHeng：面向中文高语境交流的隐式多模态安全基准评测
authors:
- Xiaoxiao Ma
- Xiankun Jiang
- Quan Fang
- Junjie Chen
- Shengyu Yang
- Mingxuan Cai
- Siyuan Xue
affiliations:
- Beijing University of Posts and Telecommunications
arxiv_id: '2612.20836'
url: https://arxiv.org/abs/2612.20836
pdf_url: https://arxiv.org/pdf/2612.20836
published: '2026-12-13'
collected: '2026-12-17'
category: Eval
direction: 多模态安全评测 · 隐式推理
tags:
- multimodal safety
- implicit reasoning
- benchmark
- Chinese high-context
- MLLM evaluation
- cross-modal
one_liner: 提出5984个中文图文样本的隐式安全评测基准，分离视觉/文本安全与关联，诊断MLLM隐式安全推理缺陷
practical_value: '- 在电商 UGC 审核、广告素材预审中，可借鉴其跨模态交互矩阵，将文本安全、视觉安全及两者关联拆开评估，避免仅靠单模态关键词过滤导致隐式风险遗漏。

  - 对生成式推荐文案、Agent 对话做安全评估时，引入“成功检测 vs 表面线索匹配 vs 过度拒答”的结构化指标，衡量模型是否真正理解语义而非仅匹配浅层词表。

  - 中文高语境风险（隐喻、谐音、文化梗、地域影射）提醒业务方不能直接迁移英文安全评测集，需要构建本土化的隐式安全语料与规则。

  - 若搭建内部多模态安全评测集，可参考其“受控访问 + 过滤子集”的发布方式，在合规与隐私保护前提下复用评测资源。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

**动机**：中文高语境沟通中，不安全意图常通过隐喻、谐音、文化指涉及跨模态线索隐式表达，仅看文本或图像难以识别；而现有 MLLM 安全评测多聚焦显式内容，无法考察隐式安全推理能力。

**方法关键点**：YuHeng 构建 5,984 个中文图文对，覆盖暗示性影射、性别偏见、社会经济争议、地域/文化刻板印象四类风险。设计跨模态交互矩阵，把视觉安全、文本安全及其关联分开标注，支持对单模态风险与跨模态涌现风险的细粒度诊断。同时引入结构化指标，区分模型是否真正检测到隐式不安全、是否只做了表面线索匹配、是否出现过度拒答。

**关键结果**：在代表性 MLLM 上实验发现模型存在持续的 literal bias（字面偏差）、模态主导（单一模态主导判断）、跨模态归因弱（无法正确归因风险来源）以及语义依据不足等问题，表明现有模型对中文隐式不安全内容的理解仍十分有限。

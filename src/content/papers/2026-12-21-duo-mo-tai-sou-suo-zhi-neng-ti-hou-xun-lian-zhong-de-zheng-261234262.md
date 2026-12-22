---
title: 'More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task
  Synthesis for Multimodal Search Agent Post-Training'
title_zh: 多模态搜索智能体后训练中的证据充分-必要性差距与EvidenceWeave任务合成框架
authors:
- Zi-Ao Ma
- Liyan Liu
- Zhijing Wu
- Xiaohan Yu
- Lang Mei
- Chong Chen
- Li Huang
- Chao Feng
- Jinchao Ma
- Sichen Kang
affiliations:
- Beijing Institute of Technology
- Huawei Technologies Ltd.
arxiv_id: '2612.34262'
url: https://arxiv.org/abs/2612.34262
pdf_url: https://arxiv.org/pdf/2612.34262
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: 多模态搜索Agent任务合成与后训练
tags:
- Multimodal Search Agent
- Task Synthesis
- Post-Training
- Evidence Sufficiency
- Visual Reasoning
- Qwen3.5
one_liner: 提出EvidenceWeave任务合成框架，解决多模态搜索智能体合成任务中证据充分但非必要导致监督失效的问题
practical_value: '- 在构造搜索/推荐Agent的训练任务时，不仅要求证据能支撑答案，更要验证证据是否为解决问题的必要条件：可用直接答案恢复率（direct-answer
  recovery rate）和在线视觉访问依赖性等指标筛选任务，过滤掉仅靠文本即可回答的伪多模态任务。

  - 借鉴EvidenceWeave的原子关系组合方式，将商品属性、评论、图片等多源信息拆解为最小关系单元，再组合成多跳依赖链，同时让中间答案保持隐式，迫使Agent真正执行多步检索与推理，而非一步到位猜测答案。

  - 对搜索Agent的评估，可加入“证据使用多样性”与“证据连接度”维度，检查模型是否充分利用多模态来源，避免仅依赖单一文本信号，从而提升对长尾、视觉依赖类查询的泛化能力。

  - 微调数据合成时，重点监控中间答案是否泄漏到提示中：如果问题本身已经暴露了下一步搜索词或实体，会削弱训练信号的难度，可通过匿名化或关系改写来修复。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：多模态深度搜索智能体越来越多地依赖合成任务进行后训练，但现有任务合成方法仅保证证据足以回答问题，却未保证证据是回答问题所必需的。作者将这种“能构造出可答问题，但解决时未必需要该证据”的错配称为“充分-必要性差距”：视觉事实可能通过文本恢复、预期前提可被绕过、中间答案可能泄漏到提示中，导致任务表面有效却无法监督目标能力。

**方法关键点**：提出EvidenceWeave框架，从证据访问、前提依赖、信息暴露三个维度联合解决该差距。首先将原始多模态素材拆解为合格的原子关系，再组合成多步依赖结构，并保持中间答案隐式不暴露，使证据获取和中间推理真正与查询请求的信息绑定。

**关键结果数字**：实验显示EvidenceWeave生成的查询比公开查询具有更低的直接答案恢复率，且显著依赖在线视觉访问；正确的教师解中涌现了视觉证据获取与使用行为。在Qwen3.5-27B上微调后，五个核心基准上的性能均有提升，优于同骨架下使用公开查询的替代方案，证据使用更加多样且连接更紧密。

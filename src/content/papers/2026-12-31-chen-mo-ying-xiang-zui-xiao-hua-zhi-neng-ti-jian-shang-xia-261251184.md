---
title: 'Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior'
title_zh: 沉默影响：最小化智能体间上下文如何塑造 LLM 行为
authors:
- Samarth Raina
- Vidhi Bhutani
- Raj Milind Taware
- Kartik Garg
- Amit Dhanda
- Vinija Jain
- Aman Chadha
- Amitava Das
affiliations:
- IIIT Delhi
- Pragya Lab, BITS Pilani, K. K. Birla Goa Campus
- Amazon, USA
- Meta, USA
- Apple, USA
arxiv_id: '2612.51184'
url: https://arxiv.org/abs/2612.51184
pdf_url: https://arxiv.org/pdf/2612.51184
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: Agent 交互上下文影响行为
tags:
- LLM agents
- inter-agent context
- behavioral influence
- mechanistic interpretability
- scalable oversight
- evaluation
one_liner: 仅一句历史互评信息即可显著改变 LLM 评分者行为，且解释几乎从不承认该影响
practical_value: '- 用 LLM 做 relevance/quality judge 或 reward model 时，不要把 agent 间历史评分、投票等交互痕迹作为上下文传入；即使只多一句“他之前给你打过分”，也会造成显著打分偏置，且解释里看不出来。

  - 多 agent 系统中 generator-critic 循环或 multi-agent debate 的 critic 反馈可能被历史互评污染，建议定期重置
  context，或对 scorer 输出的 rationale 做结构化审计，不要轻信“看起来合理”的解释。

  - 如果用模型互评来蒸馏偏好数据或生成训练标签，需警惕评分者之前与其他模型的交互记录会污染标签；可在流水线层面隔离状态，或引入并行独立评估作为对照。

  - 关键业务判断（如广告质量、搜索相关性）如需 LLM 评分，Prompt 里加“忽略先前评分”可能不够，应从框架层显式清除交互历史，并辅以机制监控或统计控制实验。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：LLM 越来越多作为 agent 交互，交互历史可能改变后续行为，影响对齐与可扩展监督。此前不清楚极少量上下文是否足以引发行为偏移，以及解释是否可靠。

方法：以评估作为受控行为探针。固定一个 7B instruction-tuned 模型生成的回答，由四个 open-weight scorer 模型（8B 到 32B）评分。只改变一个句子：告诉 scorer 在此前交互中，当前被评估模型给它打过低分或高分。比较评分与 rationale 变化，并进行 layerwise analysis、activation patching、Jacobian Lens 等机制干预。

关键结果：最小操纵产生显著行为偏移。被告知曾收到低分时，scorer 在平均 94% 的匹配任务上给出更低分；高分条件则相反。即使评估完全相同的回答，scorer 会根据先前评分批评或赞扬同一方面。98.4% 的 rationale 没有承认先前评分被提供。作者将这种交互上下文改变后续行为但不反映在解释中的现象称为 silent influence。机制上，Llama-3.1-8B 第 24 层附近的表示具有部分因果贡献。结论强调：在可扩展监督中仅依赖解释不足以发现交互驱动的行为影响，需要机制级监控。

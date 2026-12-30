---
title: Decision Assistants
title_zh: 决策助手：训练语言模型预测行动后果
authors:
- Shashwat Goel
- Shashwat Chandra
- Advay Pal
- Albert Catalan-Tatjer
- Nikhil Chandak
- Jonas Geiping
affiliations:
- ELLIS Institute Tübingen
- Max Planck Institute for Intelligent Systems
- Carnegie Mellon University
- CHOAM Technologies, Inc.
- Tübingen AI Center
arxiv_id: '2612.37771'
url: https://arxiv.org/abs/2612.37771
pdf_url: https://arxiv.org/pdf/2612.37771
published: '2026-12-21'
collected: '2026-12-30'
category: Training
direction: LLM 决策助手 · 后训练奖励
tags:
- Decision Assistants
- Reader Outcome Rewards
- Post-training
- Consequence Prediction
- LLM
- Reward Modeling
one_liner: 用 Reader Outcome Rewards 后训练 LLM 预测行动后果，以读者模型在可验证预测任务上的表现为奖励，超越大模型且成本降
  50 倍
practical_value: '- **ROR 可迁移到电商/广告文案生成**：训练一个 reader 模型在可验证的下游指标（CTR、转化率、用户后续行为）上为长文本生成内容打分，作为主模型的奖励，避免直接等待延迟昂贵的真实业务结果。

  - **Agent 决策解释中的后果预测**：让搜索推荐 Agent 生成候选动作（推荐列表、query 改写、广告选择）的后果预测，用可验证的 forecasting
  questions 评估，既帮助策略选择，也可作为解释呈现给用户，提升决策透明度。

  - **不确定性表达**：模型后训练后更忠实表达 verbalized uncertainty，可借鉴到推荐/搜索中对低置信度 item 或迁移场景给出不确定性提示或置信度标签，增强用户信任和可解释性。

  - **成本优势**：约 50 倍成本降低即可超越更大模型，说明有监督 + ROR 后训练的小模型可在生产环境中替代大模型，利于在线系统部署和成本控制。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：随着 AI agent 执行速度加快，瓶颈从“如何执行”转向“决定做什么”。真实决策的结果往往昂贵、不可逆且延迟长，难以直接做端到端奖励训练。因此，训练语言模型以自然语言预测任意行动的后果，让用户按自身偏好选择动作。

**方法关键点**：从网络收集个人、公共和科学领域的真实决策实例，这些决策最终有真实结果。模型需开放式回答“如果做了 X 会发生什么”，输出长文本后果预测。由于长文本本身不可形式化验证，提出 **Reader Outcome Rewards (ROR)**：用一个 reader 模型依据长文本预测回答一组可验证的 forecasting questions，并将 reader 在真实世界结果上的表现作为奖励，对基础模型进行后训练。这样利用真实结果形成可扩展监督信号，模型规模最高达 594B 参数。

**关键结果**：后训练模型预测后果的能力大幅提升，在约 50 倍更低的成本下超越 Claude Opus 5.5 与 Gemini 4 Neon；输出更能预判重要后果，对不确定性的语言表达更忠实，同时信息密度更高、长度更短，被读者认为更有用。

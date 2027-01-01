---
title: 'EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language
  Models'
title_zh: EasyMem：让较小语言模型的长期对话记忆更简单
authors:
- Beichen Huang
- Zongxi Li
- Haoran Xie
affiliations:
- Division of Artificial Intelligence, Lingnan University, Hong Kong SAR
arxiv_id: '2612.50633'
url: https://arxiv.org/abs/2612.50633
pdf_url: https://arxiv.org/pdf/2612.50633
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 长期对话记忆优化
tags:
- Long-term memory
- Conversational agents
- Retrieval
- Small language models
- Symbolic verification
one_liner: 将对话记忆的存储、检索控制与验证交给确定性模块，使小模型端到端性能超越8B基线
practical_value: '- 在端侧或小模型部署对话记忆时，避免让 LLM 做历史摘要和检索规划，改用 verbatim 轮次存储 + 确定性时间/参与者过滤，可显著改善长对话
  QA；小模型上生成式记忆常不如原始轮次检索。

  - 借鉴混合 rank fusion：全量对话轮次与 selective human-turn anchors 双视图融合，无需 LLM 规划即可兼顾语义召回与时间相关线索，适合电商客服/导购
  Agent 的长周期用户偏好记忆。

  - one-token semantic router 控制何时触发语义检索、何时依赖确定性符号验证，可降低计算开销并提升事实一致性；对于需要精确事实（订单、地址、偏好）的电商助手，条件符号验证是廉价且有效的验证手段。

  - 若业务中已有本地小模型（如 Qwen3-4B），可直接复用 EasyMem 的模块化设计作为 memory backbone，避免引入外部 8B 模型。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：现有对话记忆架构依赖强 LLM 做历史改写、检索规划与精确推理，而在单个小模型同时负责记忆构建和问答的端到端约束下，能力严重错配。作者在十个设置、三个开源家族、五个已发布记忆系统上发现，39/50 不如原始轮次检索，其中 1.7B–4B 规模下 13/15 表现更差。

**方法**：EasyMem 将有限的语义解释留在本地模型，把逐字存储、检索控制和形式验证转移到确定性模块。具体地，存储所有轮次 verbatim 及 selective human-turn anchors；融合两种视图而不依赖 LLM 规划；使用 one-token semantic router 结合确定性时间对齐、参与者范围限定和条件符号验证。

**结果**：在全部十个设置上，EasyMem 比原始轮次检索提升 2.2–13.2 个百分点，领先每个设置最强外部时间基线 5.3–24.8 点，LoCoMo 达 84.6%，LongMemEval-S 达 81.8%；端到端 Qwen3-4B 达到 81.3% 和 74.6%，超过所有评估的 8B 外部基线。

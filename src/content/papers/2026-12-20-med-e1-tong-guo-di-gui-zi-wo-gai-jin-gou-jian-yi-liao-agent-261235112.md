---
title: 'med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive
  Self-Improvement'
title_zh: med-e1：通过递归自我改进构建医疗 Agent 行动基础设施
authors:
- Huihui Xu
- Lei Chen
- Pengcheng Chen
- Yirong Chen
- Zhongxing Chen
- Ziyang Chen
- Ye Du
- Qi Duan
- Huachen Gao
- Shujian Gao
arxiv_id: '2612.35112'
url: https://arxiv.org/abs/2612.35112
pdf_url: https://arxiv.org/pdf/2612.35112
published: '2026-12-20'
collected: '2026-12-24'
category: Agent
direction: Agent 工具/插件库递归自我改进
tags:
- Agent
- Self-Improvement
- Plugin Library
- Medical AI
- Tool Use
one_liner: 提出 med-e1 插件库与递归自我改进引擎，自动进化医疗插件并提升多模型多基准表现
practical_value: '- 将业务 Agent 的工具、数据源和操作流程抽象为可插拔的插件库，用 LLM 驱动的 step proposer + 验证任务
  + 回滚机制自动维护，减少手工构建成本，适用于电商搜索推荐 Agent 的提示词、召回策略或工具配置更新。

  - 采用外环 proposer 优化内环的策略，使自我改进机制本身可进化，可以用于推荐 Agent 的策略调优（如排序融合权重、query 改写规则），避免每次依赖人工调整。

  - 插件库在不同基础模型间迁移仍保持效果，说明将业务能力封装为模型无关的模块比绑定特定 LLM 更通用，可构建跨模型复用的推荐/广告 Agent 能力层。

  - 工程上设置验证任务防止插件过拟合单次任务，隔离角色和服务保证生产稳定性，可借鉴到 Agent 版本管理与安全发布流程。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：医疗 Agent 需要咨询参考来源并判断建议是否适用于当前患者，其参考来源、工具和临床技能构成行动基础设施。手工构建与维护不现实，尤其当 Agent 覆盖更多专科和任务时。

**方法关键点**：med-e1 是一个插件库，将逐步临床技能与 15 个工具、75 个参考来源配对。其进化引擎通过插件级递归自我改进构建该库：step proposer 读取任务 Agent 的会话并编辑插件，使用人类按需提供的源；验证任务周期性决定保留还是回滚编辑后的库；外环 proposer 进一步修订指导后续 step proposer 的策略，使进化机制自身可进化。引擎还防止插件拟合个别任务，并隔离角色与服务。

**关键结果**：用 Qwen3.8-27B 进化后，med-e1 在 MedXpertQA、HealthBench Professional、MentalHealthBench 上分别提升 +7.22、+14.47、+10.81。插件迁移到多个模型家族（如 Mistral、GLM、Ling 等）的基础模型上仍然有效，说明插件具有跨模型通用性。

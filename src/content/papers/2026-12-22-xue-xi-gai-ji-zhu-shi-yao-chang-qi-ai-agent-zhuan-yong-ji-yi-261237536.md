---
title: 'Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents'
title_zh: 学习该记住什么：长期 AI Agent 专用记忆写入器
authors:
- Heng You
- Jinyi Liu
- Haoran Li
- Yuanliang Zhu
- Hao Wei
- Xiaoyong Chen
- Qiyu Wu
- Dong Li
- Yan Zheng
- Jianye Hao
affiliations:
- MemoraX AI Team
arxiv_id: '2612.37536'
url: https://arxiv.org/abs/2612.37536
pdf_url: https://arxiv.org/pdf/2612.37536
published: '2026-12-22'
collected: '2026-12-23'
category: Agent
direction: Agent 长期记忆写入模型训练
tags:
- memory writer
- GRPO
- long-term memory
- RLHF
- structured memory
- efficiency
one_liner: 训练专用记忆写入模型，通过 SFT+两阶段 GRPO 实现质量与效率可控的记忆生成
practical_value: '- 将记忆写入从通用 LLM 中拆出，训练 9B 专用 writer：在电商客服/购物助手中，可用小模型实时把会话转成结构化用户画像与状态，降低每次
  LLM 调用成本。

  - 五字段 schema（bucket_type, subject_key, predicate_key, text, source_ids）可直接借鉴到用户画像、session
  状态存储：subject_key 绑定实体，predicate_key 表达关系，source_ids 溯源，减少跨实体属性错配。

  - 两阶段 GRPO：先放宽长度惩罚以最大化下游 QA 质量，再加强长度惩罚压缩存储，得到 Quality/Efficient 两个操作点；在推荐/Agent
  中可按流量成本切换，单模型还可用 DPO+蒸馏做 prompt 切换。

  - 评估时固定 retriever/answer/judge，只变 writer，避免把系统架构差异与模型训练增益混淆；业务上线记忆模块时应采用同样的组件分离评估。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

## 动机
长期记忆是 AI Agent 在跨会话任务中维持用户信息与状态的基础，但通用 LLM 仅靠 prompt 难以同时控制信息完整性、结构一致性和输出成本。记忆写入不是摘要，而是在下游问答目标下做信息选择与结构化表示：漏写关键事实导致不可恢复，全量写入则增加存储、检索干扰和输入成本。

## 方法关键点
- **专用模型与 schema**：基于 Qwen3.5-9B 训练专用 memory writer，输出统一五字段结构化记忆：`bucket_type`（语义类别）、`subject_key`（实体关联）、`predicate_key`（关系）、`text`（自包含事实，保留时间/条件/状态）、`source_ids`（证据溯源）。
- **Add-only 写入协议**：仅从当前轮次生成新记忆，不显式更新/删除；历史仅用于指代消解，历史中仅出现且未在当前轮被确认或改变的信息不写入。
- **数据构建**：从金融、医疗、伴侣、办公、小说等多源语料构建 history-aware 窗口，监督目标包括非空记忆和空输出，教会模型选择性写入与克制。
- **两阶段训练**：SFT 建立结构化写作基础；随后两阶段 GRPO 使用相同奖励结构（下游 QA 分数 + 长度惩罚），第一阶段从 SFT 出发、弱化长度惩罚得到 Quality Writer，第二阶段从 Quality Writer 出发、强化长度惩罚得到 Efficient Writer。
- **评估框架**：EvalFramework 固定下游 retriever/answer（DeepSeek-V4.1-Flash-1017）/judge（GPT-6.1 Sol），只比较 writer 贡献；私有 MemoraX-MemBench 覆盖 31 个来源、7 大能力族。

## 关键结果
- 在三个内部监控集上，Quality Writer 将三集平均离线 QA 从 SFT 的 76.68 提升到 92.49（+15.81），存储从 32.2% 提升到 100% 基线；Efficient Writer 在此基础上将序列化记忆 token 总量减少 52.1%，QA 仅下降 3.13 分（仍高于 SFT 12.68 分）。
- 8 个公开基准（LoCoMo、LoCoMo-Refined、PersonaMem 等）中，每个基准的最高分均由 Quality Writer 或 Efficient Writer 的 MemorySystem 获得；Quality 在 6 个基准领先，Efficient 在 Travel 和 Shop 领先。
- 统一探索：directional DPO + dual-teacher 离线蒸馏可让单个 dense 模型通过 system prompt 在 Quality/Efficient 模式间切换。

**最值得记住的一句话**：先优化下游 QA 提升质量、再强化长度惩罚压缩效率的两阶段 RL 轨迹，比直接学短或 prompt 压缩更有效——在保留 52.1% 存储削减的同时几乎不损失下游问答能力。

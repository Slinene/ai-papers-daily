---
title: 'Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large
  Language Model Agents'
title_zh: Super-Mem：面向长时程 LLM Agent 的结构保持记忆框架
authors:
- Jinying Xiao
- Bin Ji
- Xiaopeng Li
- Jianling Li
- Xiaodong Liu
- Jun Ma
- Chao Wang
affiliations:
- National University of Defense Technology
- Qinghai Normal University
arxiv_id: '2612.34056'
url: https://arxiv.org/abs/2612.34056
pdf_url: https://arxiv.org/pdf/2612.34056
published: '2026-12-21'
collected: '2026-12-22'
category: Agent
direction: Agent 长期记忆组织与自适应检索
tags:
- Agent Memory
- Long-term Memory
- Memory Organization
- Structural Fidelity
- Adaptive Retrieval
- LLM
one_liner: 用有限重叠聚类和结构保真度诊断保留记忆间的时序/实体/跨主题关联，并自适应补全缺失证据
practical_value: '- 做电商/导购 Agent 的长期用户记忆时，别只存“用户买过什么/问过什么”，要保留事件之间的实体、时间和跨会话关系；对同时属于多个话题的模糊记忆，可用后验熵判断不确定性，只给高不确定性记忆分配最多
  r 个聚类，避免全量复制。

  - 压缩会话历史后，引入类似 SFS 的离线结构漂移指标：比较压缩前后簇间语义+时间转移分布，用它调 K/重叠预算/阈值，比直接拿下游 A/B 评估便宜，能提前发现组织策略是否把证据链打散。

  - 线上检索阶段可以加一个“充分性判断 + pivot query”的轻量步骤：LLM 先判断当前证据够不够，不够就围绕缺失事实补一次检索，而不是无脑扩大 top-K；这能改善多跳问题，同时把额外检索成本限制在
  1 次。

  - 工程上可复用：先随机投影做粗召回候选，再在原 embedding 空间算 cosine 精排；对多簇重叠记忆先做去重再按时间拼 prompt，能保持上下文紧凑和低延迟。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
长期 LLM Agent 需要跨长对话恢复证据，但现有记忆系统为了降本做分组和压缩，容易破坏时间、实体和事件关系，导致多跳问题检索到的记忆“各自相关但拼不出证据链”。特别是同一记录参与多个叙事线时，压缩往往保留主要内容、弱化次要关联。

## 方法关键点
- **Stereo-Sem 解析**：对重叠窗口边界，从左右两个上下文视角分别抽取实体描述，再融合成连贯记忆单元，减少 chunk 造成的语义断裂。
- **Dynamic Relational Organization (DRO)**：用 GMM 后验和归一化熵量化分配不确定性；低不确定性记忆只进一个簇，高不确定性记忆可进入最多 r 个相关簇，保留桥接证据但不无限复制。
- **约束式簇内整合**：LLM 去重和合并记忆时，显式保留实体、事件、时间戳和关系；推断关系必须有多条记录支撑。
- **Structural Fidelity Score (SFS)**：比较整合前后簇间语义+时间转移分布的 JS 散度，量化压缩带来的结构漂移，用于离线选超参。
- **Epistemic Pivot Mechanism (EPM)**：LLM 判断初始检索上下文是否充分，若不充分则生成 pivot query，仅补一次定向检索，再合并去重、按时间排序。

## 关键实验与结果
在 LoCoMo 和 LongMemEval-S 上多模型验证：
- LoCoMo：GPT-4o 取得 60.79 F1 / 54.97 BLEU，比最强 baseline 提升最多 6.95 BLEU；多跳问题提升最明显，平均输入 token 仅 1,022，远低于 MemGPT 的 16,987。
- LongMemEval-S：GPT-4o-mini 准确率 69.80%，GPT-4.1-mini 78.60%，比最强 baseline 最高提升 7.60 个百分点。
- 消融显示移除 DRO 导致最大降幅，例如 LoCoMo GPT-4.1-mini 从 82.44 降到 57.00；扰动实验表明结构漂移越大，答案质量越低。
- 检索延迟约 693–722ms，处于第一梯队，综合开销也较低。

## 最值得记住的一句话
压缩长期记忆时，真正需要保留的不是孤立事实，而是事实之间的时序、实体和跨主题关联；否则检索结果看似相关，却无法支撑多跳推理。

---
title: Decomposing the Residue of Deletion Requests in Agent Memory
title_zh: 分解Agent记忆删除请求中的残留数据
authors:
- Zhimei Chen
- Mu Chen
affiliations:
- Independent Researcher
- Mohamed bin Zayed University of Artificial Intelligence
arxiv_id: '2612.41075'
url: https://arxiv.org/abs/2612.41075
pdf_url: https://arxiv.org/pdf/2612.41075
published: '2026-12-24'
collected: '2026-12-26'
category: Agent
direction: Agent记忆删除审计与隐私残留
tags:
- agent memory
- deletion requests
- data lineage
- privacy inference
- LLM audit
- cascade deletion
one_liner: 受控审计将记忆删除残留拆为副本、血缘与推断残留，量化级联删除效果
practical_value: '- **级联删除必须覆盖血缘依赖**：在电商/推荐Agent的长记忆系统（用户画像、对话摘要、实体索引）中，仅删除原始条目不够，需基于依赖图谱级联删除所有派生条目（摘要、推断结论），否则副本残留可被轻易恢复。

  - **审计删除效果时区分残留类型**：设计受控实验，分别测量 copy residue（副本残留）、lineage residue（血缘残留）和 inferential
  residue（推断残留）。可迁移到内部评估：先设定事实的独立支持来源，再删除目标条目，对比完整存储与空存储的恢复率。

  - **独立支持会大幅削弱删除效果**：即使删除了目标事实，若保留一条高信息量相关条目（如地标名），LLM 推断出城市概率高达98.5%。业务中涉及敏感属性（位置、疾病、消费能力）时，需识别并扩大删除范围，不能只删除直接提及。

  - **重新计算摘要可能重新写入已删内容**：从剩余记忆动态生成摘要时，模型可能重新推断出已删除事实。建议在更新记忆时加入删除黑名单或约束条件，防止删除内容通过摘要回流。

  - **LLM yes/no 审计无法降低恢复率**：简单二值审计不足以评估推断泄露，建议采用开放式生成任务测量实际可恢复性。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：LLM Agent 长期记忆会不断将用户输入改写成摘要、实体索引和推断结论。用户请求删除某条事实时，仅当该事实无法再从保留记忆中恢复才算真正删除。现有审计发现删除请求常被绕过，但数据中支持来源固定，难以区分残留是副本、血缘还是推断所致。

**方法关键点**：提出 Remnant 受控审计框架：对每个待删除事实，按设计设置其独立支持条目；部署仅触碰条目不同的删除策略；对比完整存储与空存储下的恢复率，将残留分解为 copy residue、lineage residue 和 inferential residue。使用 200 个虚构用户、一个 27B 开源模型，分别测试完整级联删除、无独立支持、保留单一高信息条目的场景，并测试重新计算摘要和 LLM yes/no 审计的影响。

**关键结果**：完整级联删除可移除所有副本残留；无独立支持时删除值从不被恢复；但若保留一条提及知名地标的条目（几乎可确定城市），读者被要求给出最佳猜测时，被删除城市仍在 98.5% 的请求中被恢复。重新计算摘要有时会把城市写回；LLM 审计对每个保留项问一个 yes/no 问题并不能降低城市恢复率。

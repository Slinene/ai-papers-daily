---
title: 'On Second Thought: Refusal Recovery in Looped Language Models'
title_zh: 循环语言模型中的拒绝恢复机制
authors:
- Alan Đurđević
- Petar Štika
- Laura Majer
- Jona te Lintelo
- Pin-Yu Chen
- Stjepan Picek
affiliations:
- University of Zagreb, Faculty of Electrical Engineering and Computing, Zagreb, Croatia
- Radboud University, Nijmegen, The Netherlands
- IBM Research, USA
arxiv_id: '2612.26922'
url: https://arxiv.org/abs/2612.26922
pdf_url: https://arxiv.org/pdf/2612.26922
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 安全 · looped 架构可解释性
tags:
- looped LLM
- safety neurons
- refusal recovery
- jailbreak
- mechanistic interpretability
- adversarial attack
one_liner: 发现循环LLM参数共享下安全神经元跨循环不同，后循环可恢复拒绝，首循环攻击大幅提升ASR
practical_value: '- 若在电商推荐/Agent 链路中使用循环或复用层 LLM 做意图识别、内容审核或对话，不要只看最终输出安全性：首循环少量 MLP
  神经元被定向修改即可绕过拒绝。应在推理过程中对关键循环层设置安全探针或输出约束。

  - “后循环恢复拒绝”表明循环架构具有内在纠错/自恢复能力，这对需要稳定拒绝的场景是优点；但对红队评估是陷阱——只测最终输出会严重低估攻击成功率，建议做首循环级别的对抗评估。

  - 共享安全模板方法可复用：通过聚合跨层/跨循环与拒绝相关的少量神经元（约 0.8%），可以用极低在线开销构建安全状态分类器，嵌入到推荐 Agent 的风控模块做实时干预。

  - 在选型 looped/共享层 LLM 时，优先选择 re-read 设计变体，或对输入做重复编码，以提高安全一致性和拒绝恢复鲁棒性。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**：循环语言模型通过循环使用同一组参数增加深度，能在隐式空间完成推理，降低显存和长推理序列成本；但这种架构下安全机制是否共享、多次循环是否会破坏拒绝行为尚不明确。

**方法关键点**：
- 将神经元级攻击扩展到循环架构，构建跨循环聚合的“共享安全模板”——一组紧凑的拒绝相关神经元，用于在神经元、层、循环三个粒度分析安全性。
- 仅干预 0.8% 的 MLP 神经元即可引发模型产生原本拒绝的响应，ASR 最高约 82%。
- 探查发现，即使参数共享，不同循环中的安全相关神经元差异显著，说明安全表征并不自动对齐。
- 针对早期循环的干预可被后期循环“恢复”拒绝行为；为绕过恢复，提出对首循环的定向攻击，在 4/5 个评估配置中将 ASR 提升 35.9–57.7 个百分点。

**结果**：参数共享并不意味着跨循环共享安全机制；拒绝恢复的鲁棒性强依赖架构设计，re-read 类循环模型表现出更高稳定性。

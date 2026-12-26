---
title: 'Memory in the Last Place: Stored Records for Coding Agents with a Bounded
  Net Loss'
title_zh: 最后位置记忆：编码代理的有界净损失存储记录
authors:
- Mehmet Iscan
affiliations:
- PythaLab
- Yildiz Technical University
arxiv_id: '2612.41406'
url: https://arxiv.org/abs/2612.41406
pdf_url: https://arxiv.org/pdf/2612.41406
published: '2026-12-24'
collected: '2026-12-26'
category: Agent
direction: LLM 编码代理记忆规则与损失控制
tags:
- LLM Agent
- Memory
- Bounded Loss
- Code Repair
- Last-Place Rule
- Prepaid Budget
one_liner: 提出 last-place 记忆规则与预付损失账户，使编码代理使用记忆时净损失有界，无需学习记录可信度
practical_value: '- 在电商搜索/推荐 agent 中使用历史记忆（如 query 改写、用户偏好片段）时，可借鉴 last-place 规则：先无记忆推理，失败后再注入一条记忆作为最后尝试，仅当结果通过离线指标或在线验证才保留该记忆，避免常规推理被不合适记忆干扰。

  - 为每个记忆注入分配成本并建立共享预算账户，确保线上整体净损失有界，适合高流量、高风险场景；例如每次使用历史成功改写记录计入固定成本，预算耗尽则停止注入，避免错误记忆累加损害。

  - 离线评估记忆策略时，构造正负样本（正确修复和错误补丁），回放任务流测量净增益和最大净损失，并给出置信区间；可迁移到评估 query 推荐 agent 的记忆是否带来真实净收益。

  - 对通过测试的解决方案永不替换的结论，可推广到推荐结果缓存：一旦某个推荐结果经过验证（如用户点击），即使后续注入记忆也不应覆盖，通过预算控制确保不劣化。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**  
LLM 编码代理使用早期问题的记忆记录，但不合适的记录可能使代理失败本可单独解决的任务。已有保证仅适用于期望或高概率场景，无法保证每次运行。  

**方法关键点**  
提出 last-place 记忆规则与预付损失账户。代理先无记忆工作，仅当所有尝试失败测试后，才将一条记录放入干净上下文中做最后一次尝试，且仅当通过测试才保留该记录。所有最后尝试共享一个预算账户，预算覆盖每次尝试的成本和最坏情况伤害，直到人类或隐藏测试评估，且各 issue 之间互不影响。证明三个性质：若评估正确、成本和伤害有界且 issue 独立，则（1）通过测试的解决方案永不被替换；（2）预算持续时，即使 oracle 选择器在额外重试与最后尝试之间选择，其增益最多比两者都做多出每个失败 issue 一次尝试的成本，除测试错误外；（3）每次运行最后尝试的净损失始终在预算内。  

**关键结果**  
在 Qwen3.5-4B 和 Qwen2.5-1.5B 上离线评估 274 个 MBPP+ 和 108 个 HumanEvalFix 函数。使用包含修复的记录时，较大模型每失败函数净增益 0.461（95% CI 0.346–0.576）；较小模型仅含故障描述无显著增益。对于错误补丁，对比停止策略损失低于 0.05，对比另一次重试损失为 0.082。在 400 条包含通过测试的错误补丁的流中，预算 5 将最大净损失限制在 4.0 个函数，而无预算时为 30.8。

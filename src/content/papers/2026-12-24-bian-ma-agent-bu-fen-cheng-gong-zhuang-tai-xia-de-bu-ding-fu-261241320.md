---
title: Patch-Conditioned Regression Recovery from Partial Success in Coding Agents
title_zh: 编码 Agent 部分成功状态下的补丁条件回归恢复
authors:
- Lang Hong Nguyet Anh
- Ho Viet Duc Luong
affiliations:
- Hanoi University of Science and Technology
arxiv_id: '2612.41320'
url: https://arxiv.org/abs/2612.41320
pdf_url: https://arxiv.org/pdf/2612.41320
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: 编码 Agent 弹性 · 回归恢复评估
tags:
- coding agents
- program repair
- regression recovery
- agent resilience
- SWE-bench
one_liner: 提出 Repair-the-Repair 基准，评估编码 Agent 在部分成功状态下修复回归并保留目标修复的能力，Recovery@1 仅
  11.9%–23.9%
practical_value: '- 评估 LLM Agent 修改推荐策略/规则/代码时，不能只看最终是否解决目标问题，要同时监控是否引入对其他指标或已有功能的回归；可将“不破坏既有功能”作为显式约束写入
  prompt 或评估 checklist。

  - 借鉴 Repair-the-Repair 构建回归恢复验证集的思路：从线上或离线 Agent 轨迹中收集自然发生的“部分成功”状态，做行为验证，用于回归测试和后续迭代。

  - 失败模式启示：模型更倾向保留新修复而忽略回归，说明需要额外激励或两阶段流程，例如先修复回归再合并目标修复，或引入 reward model 显式惩罚回归。

  - 同一 issue 的不同中间状态导致恢复结果差异明显，建议对关键 Agent 操作保存中间状态和轨迹，支持回滚、重试和可恢复性分析。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：自主编码 Agent 常以最终 patch 是否解决 issue 作为唯一评价，但中间状态可能既非完全失败也非正确：它修复了目标行为，却引入了对已有功能的回归。这类部分成功状态下的恢复能力缺乏系统评估。

**方法关键点**：定义 Patch-Conditioned Regression Recovery (PCRR)——Agent 必须修复引入的回归，同时不撤销已实现的目标修复。构建 Repair-the-Repair 基准，包含 67 个行为验证的部分成功状态，覆盖 43 个 SWE-bench issue，来自自然发生的编码 Agent 输出与执行轨迹。在三种模型家族、两种恢复条件下评估，并分析失败结构、显式暴露双恢复义务的效果，以及同一 issue 多个验证 PCRR 状态间的结果差异。

**关键结果**：完整恢复困难，Recovery@1 仅 11.9%–23.9%。恢复失败呈结构化：模型更常保留目标修复而回归未解决，而非修复回归却丢失目标修复。显式暴露两个恢复义务一致提高回归修复率，但对目标保留和完整恢复的影响因模型而异。14 个 issue 含多个 PCRR 状态，恢复结果在同一 issue 不同状态间常不同，即使限制在可应用的恢复编辑上仍存在行为分歧。结果表明可恢复性不仅取决于软件 issue，还取决于 Agent 创建的中间状态，推动 Agent 弹性成为编码 Agent 评估的重要维度。

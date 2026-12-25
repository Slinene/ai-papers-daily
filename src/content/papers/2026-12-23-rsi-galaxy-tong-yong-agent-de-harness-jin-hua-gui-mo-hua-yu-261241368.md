---
title: 'RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents'
title_zh: RSI-Galaxy：通用 Agent 的 Harness 进化、规模化与内化
authors:
- Yingxin Li
- Mingqiao Liu
- Kaiyu Jiang
- Yiyang Fan
- Muxi Diao
- Lele Yang
- Chunyang Li
- Xikai Liu
- Xiaohui Chen
- Bin Wen
affiliations:
- KlingAI Research
arxiv_id: '2612.41368'
url: https://arxiv.org/abs/2612.41368
pdf_url: https://arxiv.org/pdf/2612.41368
published: '2026-12-23'
collected: '2026-12-25'
category: Agent
direction: Agent harness 进化与内化
tags:
- Agent Harness
- Self-Improvement
- MCP
- SFT
- Tool Use
- Harness Internalization
one_liner: 将逐任务 harness 进化、1 万+MCP 任务规模化与 SFT 内化结合，得到无需自定义 scaffold 的通用 agent
practical_value: '- 电商/客服 Agent 可将 harness 拆成 Prompt / Plan / Tool / Memory / Compact
  五个可插拔模块，固定主循环；简单任务关闭重型 Plan / Compact，降低延迟与 token 消耗。

  - 内部评测或数据采集时，借鉴 scalar reward + 五阶段沙箱隔离，防止优化过程接触 hidden tests / 参考答案，避免奖励黑客，生成干净可训轨迹。

  - 将多套 harness 跑出的成功轨迹 SFT 回单一模型，推理时去除自定义 scaffold，能降低线上部署复杂度和维护成本；适合把多版导购/搜索 Agent
  策略蒸馏成统一模型。

  - 用大规模异构 MCP 任务池生成多样化成功轨迹，尤其是静态重试无法解决的 long-tail 任务，可扩充推荐/广告 Agent 的工具使用与规划训练数据。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
长程 LLM Agent 的可靠性高度依赖 harness（prompt、planning、tool、memory、context 工程）。静态 harness 必须在不同工作流之间折中：重调查任务要完整状态持久化，高风控任务要严格变更边界，短任务又会被重度规划/压缩拖慢。已有自动 harness 优化要么在固定 benchmark 上演化一个共享 scaffold，要么从少量人工配置中采样，覆盖不足。

## 方法关键点
- **Evolve**：固定 Main Loop（兼容 Codex、Claude Code、DeepSeek Harness、Pi、ReAct），只优化五个模块：Prompt、Plan、Tool、Memory、Compact。逐任务运行 bounded Generate → Analyze → Evolve 循环，最多 5 轮；preflight checks 减少无效提交；五阶段沙箱隔离，只返回 scalar reward，防止奖励黑客。
- **Scale**：聚合 1,000+ MCP 服务，构建 10,000+ 任务 RSI-Task Galaxy；逐任务独立演化得到 RSI-Harness Galaxy，产生 7,185 个不同五模块组合，打破手工 scaffold 天花板。
- **Internalize**：收集成功轨迹 τ*，通过 SFT 蒸馏进 Qwen3.6-27B，评估时不再使用任何任务特定 harness。

## 关键结果
- 测试期：DeepSeek-V4.1-Flash-1017 上，ReAct 三基准平均 +5.55pp（73.55→79.10），Codex +4.48pp；提升集中在 Mid/Hard 任务。冻结 harness 迁移到 GLM-5.3-Flash / Qwen4-35B-A3B，分别 +5.89pp / +7.42pp。
- 数据收集期：训练池 full-score 从 h0 52.4% 提升到 h5 79.5%（+27.1pp），静态 pass@4 仅 47.8%；0/4 hard 任务恢复 65.4%；成功轨迹 assistant turns 中位数从 40 降到 24（-40%）。
- 内化后：Hybrid 三基准平均 64.93，超过 Static Pass@4 的 56.55 和 Base 的 37.60；MCPMark 79.53、AutomationBench 52.33、SkillsBench 62.92。

> 最值得记住：逐任务 harness 专业化 + 大规模多样环境收集 + SFT 内化，能把推理期定制 scaffold 的能力压回模型权重，实现无自定义 harness 的通用 agent。

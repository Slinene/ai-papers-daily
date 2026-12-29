---
title: 'BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests'
title_zh: BenchSage：从自然语言请求构建可执行 Agent 基准
authors:
- Yixuan Tang
- Yi Yang
affiliations:
- The Hong Kong University of Science and Technology
arxiv_id: '2612.40707'
url: https://arxiv.org/abs/2612.40707
pdf_url: https://arxiv.org/pdf/2612.40707
published: '2026-12-23'
collected: '2026-12-29'
category: Eval
direction: Agent 评估基准自动生成流水线
tags:
- Agent Evaluation
- Benchmark Generation
- Multi-Agent Pipeline
- Executable Tasks
- Reliability
one_liner: 用四角色流水线自动生成高质量可执行 Agent 评估基准，提升任务区分度和可靠性
practical_value: '- 构建内部 Agent 评估时，采用多角色独立审查与执行验证的流水线，避免单一模型生成不可靠测试，确保任务质量和难度适中。

  - 利用技能库思路：从历史 benchmark 或业务任务中提取可复用技能，快速组装新领域的评估任务，降低人工设计成本。

  - 使用 split-half reliability 和任务区分度等指标量化 benchmark 质量，防止任务过易导致模型排名失真，这在评估推荐/搜索 Agent
  时同样关键。

  - 从 solver 轨迹分析失败模式，例如 agent 过早停止或静默失败，提示生产级 Agent 需增加结果一致性检查和额外验证步骤。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：评估 AI Agent 需要真实环境交互测试，手工构建和验证成本高。现有自动方法生成静态问答集或依赖 Agent 从头设计任务，常产生不可靠测试。

**方法关键点**：BenchSage 自主流水线将自然语言请求转化为经过验证的 Agent benchmark。它从 1167 个现有 benchmark 论文和仓库中蒸馏出 269 个可复用技能（覆盖 15 个领域）。流水线采用四个角色：独立 Agent 在构建前审查计划，构建后通过执行验证成品任务，确保任务可执行且难度合理。

**关键结果**：在 Coding 和 Scientific Discovery 的 30 个 benchmark 上评估 14 个 solver 模型。Baseline 方法生成的任务普遍过易（多数模型得分 >81%，排名可靠性接近零）。BenchSage 实现了最高的任务区分度、split-half reliability 和 LLM-judged validity。轨迹分析发现：Coding 任务中 Agent 常因现有测试通过而过早停止，导致边缘案例失败或破坏现有功能；Scientific Discovery 中脚本运行正常但 Agent 静默失败，如跳过数据清洗或结论与自身输出矛盾。

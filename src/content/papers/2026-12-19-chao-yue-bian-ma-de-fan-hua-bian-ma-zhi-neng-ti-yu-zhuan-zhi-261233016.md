---
title: 'Generalization Beyond Coding: An Empirical Comparison of Coding Agents and
  Purpose-Built Agents'
title_zh: 超越编码的泛化：编码智能体与专用智能体的受控实证对比
authors:
- Jiacheng Sang
- Shicheng Liu
- Marquita Ellis
- Monica S. Lam
affiliations:
- Duke University
- Stanford University
- IBM Research
arxiv_id: '2612.33016'
url: https://arxiv.org/abs/2612.33016
pdf_url: https://arxiv.org/pdf/2612.33016
published: '2026-12-19'
collected: '2026-12-23'
category: Agent
direction: 通用编码 Agent 与专用 Agent 的受控比较
tags:
- Coding Agents
- Purpose-Built Agents
- Benchmarking
- LLM
- Agent Evaluation
one_liner: 首次在统一 LLM 与评估协议下对比通用编码智能体与专用智能体，发现多数专用优势消失
practical_value: '- 在电商搜索/推荐场景构建 LLM Agent 时，优先用通用 coding agent（如 Codex/Claude Code）跑通任务基线，不要过早投资定制专用
  agent；本文表明在多数非编码任务上，通用 agent 与专用 agent 无显著差异或更优。

  - 采用 AI 辅助识别与标准化 SOTA 专用 agent 的流程，建立内部 agent 选型基准，固定底层 LLM 和评估协议，避免因实现差异导致错误结论。

  - 工程实现上，警惕“复杂度陷阱”：增加多 agent 编排、自定义流程等系统复杂度可能损害性能；保持端到端、简单的通用 agent 往往更稳。

  - 对于需要精确工具（如商品价格核对、库存查询、流程可验证的业务规则）或强工具绑定的任务，专用 agent 仍有价值，可针对少部分关键链路做定制。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**
LLM 让通用 coding agent 与高度专用 agent 都能处理复杂任务，但缺少控制变量下的公平比较，不确定专用工程是否仍有优势。

**方法关键点**
引入 AI 辅助流程，系统识别、验证并标准化当前 SOTA 专用 agent，保证与通用 agent 的可比性；将 Codex 与 20 个非编码基准（金融、临床推理、数据分析、信息检索、科研等）上的专用 agent 进行受控对比，固定底层 LLM 与评估协议；进一步用 Claude Code 在 9 个基准重复实验。

**关键结果数字**
Codex 在 5 个基准显著胜出，12 个无显著差异，仅 3 个显著落后；Claude Code 复现相似整体模式。结论：在受控条件下，专用工程的许多预制优势被削弱，系统复杂度有时反而降低性能；但需要定制工具或高精度可验证流程的任务，专用 agent 依旧必要。

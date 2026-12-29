---
title: 'AFORTS: Reflective Tree Search with Pareto Guidance for Agentic Workflow Optimization'
title_zh: AFORTS：Pareto 引导的反思树搜索优化 Agentic 工作流
authors:
- Viet Anh Nguyen
- Tue Minh Truong
- Gia Nam Vu
- Thi Ha Nguyen
- Vu Tuan Dat Pham
affiliations:
- Hanoi University of Science and Technology
- VNU University of Science
arxiv_id: '2612.44590'
url: https://arxiv.org/abs/2612.44590
pdf_url: https://arxiv.org/pdf/2612.44590
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Pareto 多目标 MCTS 优化 Agent 工作流
tags:
- Agentic Workflow Optimization
- Monte Carlo Tree Search
- Pareto Optimization
- LLM Agents
- Workflow Search
- Inference Cost
one_liner: 用失败样例与块级执行轨迹引导结构/指令修正，结合 Pareto 树搜索保留质量-成本折中，自动搜索高效 Agent 工作流
practical_value: '- 在搜索推荐/query 改写等 agentic 流程自动优化中，仅用最终指标不够：把失败 case 的 block-level
  trace 和过往修改记录作为反思输入，区分“改结构”还是“改指令/提示”，可显著减少无效搜索；消融显示去掉 instruction refinement 掉
  2.04 pass@1。

  - 为线上部署保留 Pareto 非支配的 workflow archive（准确率 vs token/成本/时延），而不是只返回一个最优模型；部署时按预算选点，这种多目标
  MCTS + Dirichlet 随机偏好重采样可直接迁移到推荐 agent 的 cost-aware 搜索。

  - 用 bootstrap 置信下界做 paired query 比较，避免 LLM 随机性导致小改进被误判，适合小样本开发集上的 model/workflow
  选择；对电商 prompt/流程 A/B 评估尤其有用。

  - 自动化搜索的前期成本只需一次，推理成本节省可快速回收（MBPP 上 $0.54 搜索成本约两次评估即回本），可把“训练成本一次性、推理成本持续节省”作为立项依据。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

## 动机
LLM Agent 工作流越来越复杂，手动设计难以持续优化。自动搜索方法如 AFlow/MaAS 虽已存在，但仍有三个痛点：聚合任务得分无法定位失败来源；质量提升往往伴随推理 token/成本上升；LLM 执行随机性使小改进不可靠。AFORTS 针对这些问题，将执行证据、搜索历史与 Pareto 多目标搜索结合，自动细化 agentic workflow。

## 方法关键点
- **工作流表示**：typed model-calling/tool-using blocks 通过顺序、并行+merge、有界循环组合，保证每个候选都可执行。
- **证据引导的反思细化**：每个状态收集失败 query、block-level execution trace、历史 refinement 的 quality-cost 变化 Δz；analyst 据此判断修改类型为 Structure（结构增删改）还是 Instruction（仅改局部 prompt），proposer 再生成合法编辑。
- **Pareto 引导的 MCTS**：边维护有界 Pareto 摘要而非标量均值；每次迭代从 Dirichlet 采样偏好向量，用加权 Chebyshev utility 和 UCTw 选择边；progressive widening 控制搜索宽度；simulation 直接执行工作流；backprop 更新非支配前沿。
- **置信感知归档**：对候选 workflow 在 matched queries 上重复执行，bootstrap 得到 paired 差异置信下界，只保留 confidence-aware 非支配者，避免噪声小改进被选中。

## 关键实验与结果
在 GSM8K、MATH、MultiArith、HumanEval、MBPP、DROP 六个 benchmark 上，对比单智能体 CoT/Self-Consistency、手工 MultiPersona/LLM-Debate、自动 GPTSwarm/ADAS/AFlow/MaAS。AFORTS 平均 85.19，五/六第一。MBPP 上达到 82.70% pass@1，比 MaAS 的 80.35 提升 2.35，且推理 token 少 15.6%、推理成本低 55.7%。消融显示：去掉 instruction refinement 掉 2.04 点；去掉 analyst 掉 1.27 点但 token 降 39.04%；Pareto-MCTS 与置信归档分别贡献 0.26、0.51 点。

最值得记住：失败轨迹 + 历史修改 + Pareto 非支配解法，比单纯用最终得分和标量 UCT 更能同时拿到性能与成本收益。

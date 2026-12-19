---
title: 'Ageval: Composable and Durable Framework for Evaluating Long-Running Agents'
title_zh: Ageval：面向长时运行 Agent 的可组合持久化评估框架
authors:
- Junhao Zhuo
- Yuchen Yan
- Luhao Zhu
- Xinyin Ma
- Kaitao Song
- Xudong Cai
- Xinyu Dong
- Weiming Lu
- Jun Xiao
- Yueting Zhuang
affiliations:
- Zhejiang University
- National University of Singapore
- Apple
arxiv_id: '2612.28044'
url: https://arxiv.org/abs/2612.28044
pdf_url: https://arxiv.org/pdf/2612.28044
published: '2026-12-17'
collected: '2026-12-19'
category: Eval
direction: Agent 长时任务持久化评估框架
tags:
- Agent Evaluation
- Durable Execution
- Framework
- Long-running Agents
- Interruption Recovery
- Checkpointing
one_liner: 一个将任务逻辑、harness、环境解耦，并通过日志与快照持久化实现中断恢复的 Agent 评估框架
practical_value: '- 在电商多步 Agent 流程（如商品搜索→比价→生成推荐理由）中引入 checkpoint 机制，将每一步状态和日志持久化，遇网络故障或模型超时可按快照恢复，避免从头重跑；论文在
  10% 请求故障率下完成率从 33.3% 提升到 75.6%，token 节省 14.6%-42.8%，对线上成本控制有直接参考价值。

  - 构建内部 Agent 评测平台时，采用插件化架构将模型、harness、工具环境、任务脚本解耦，用可编程任务脚本 + 声明式插件槽，便于快速对比不同 LLM（如
  GPT-4o、Claude、Qwen）在特定电商任务上的表现；通过锁定配置和验证组件契约保证结果可复现。

  - 记录活动日志与文件快照配对，支持同进度分支和终端动作重放，可用于故障诊断和 A/B 测试：当线上推荐 Agent 出现错误时，直接回放出错步骤，定位是模型推理问题还是工具返回异常，加速迭代。

  - 实验显示模型排名随任务类型显著变化，因此业务选型时不要依赖通用 Agent 榜单，需要针对电商具体子任务（如商品标题改写、用户 query 补全、多轮推荐对话）分别建立评测集，结论才能指导生产。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：长时 agent 运行数小时，评估需跨模型/环境比较，并持久化状态以处理中断与重用，但现有框架耦合控制流与特定后端，且只保留任务结果，无交互历史与环境状态同步。

**方法关键点**：ageval 通过可编程任务脚本与声明式插件槽解耦任务逻辑、harness、执行环境和模型配置；执行前验证组件契约、锁定配置，求解时隔离参考材料。运行时将活动日志与文件快照配对，支持中断恢复、同进度分支、终端动作重放；另提供开源 Hub 追踪结果与证据。

**关键结果**：在 7 个前沿模型、5 类基准上，模型排名和资源效率因任务类型差异显著；自建长时任务注入故障，10% 请求故障率下 ageval 完成率 75.6%，对比两个从头重跑基线 33.3% 和 37.8%；固定崩溃深度下配对 token 用量下降 14.6%–42.8%。

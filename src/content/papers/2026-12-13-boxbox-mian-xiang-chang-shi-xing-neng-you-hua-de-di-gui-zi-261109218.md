---
title: 'BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization'
title_zh: BOXBOX：面向长时性能优化的递归 Harness 自改进
authors:
- Yuhao Tan
- Hanyun Jiang
- Fangkai Yang
- Yuan Yao
- Taolue Chen
- Bo Qiao
- Yu Kang
- Lu Wang
- Pu Zhao
- Xiaoxing Ma
affiliations:
- Nanjing University
- Zhejiang University
- Birkbeck, University of London
- Microsoft
arxiv_id: '2611.09218'
url: https://arxiv.org/abs/2611.09218
pdf_url: https://arxiv.org/pdf/2611.09218
published: '2026-12-13'
collected: '2026-12-17'
category: Agent
direction: Agent 自改进 harness 热重载
tags:
- LLM Agents
- Self-Improvement
- Harness Optimization
- Hot Reloading
- Performance Optimization
one_liner: 让 Agent 在任务内通过热重载递归改进 harness，在 PerfRace 上 Speedup@4h 达 1.70x
practical_value: '- 长时 Agent 任务中不要冻结执行框架：允许 Agent 根据实时指标/失败信号修改自己的 harness（提示词、工具组合、策略代码），并采用内核级热重载保留执行上下文，可显著减少重启开销。

  - 在预算固定的自动化调参/策略搜索系统中，可以把 harness 版本管理与动态切换做成基础设施：Agent 触发修订，运行时无缝加载新版本，同时保留已完成的
  trajectory 和中间状态。

  - 对比离线优化和简单 scaling，任务内递归自改进在相同时间/成本下获得更高 Speedup；对推荐/广告系统的自动实验 pipeline 有借鉴意义，但需要增加安全边界，防止不可控行为。

  - 若业务中已有 LLM Agent 做长时优化（如自动调整排序权重、生成实验配置），可复用其“任务特定经验递归改进执行框架”的思路，配合 eval 反馈信号替代参考答案。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：现有 harness 优化多为离线方法，依赖参考答案在留出任务上复用，难以应对开放式、长时运行的软件性能优化任务；长跑中暴露的新困难是离线 harness 无法覆盖的。为此引入 PerfRace 基准，研究 Agent 是否能在任务进行中利用自身经验递归改进 harness。

**方法关键点**：提出 BOXBOX，支持 Agent 主动触发完整可执行 harness 的修订，并通过内核管理热重载保留执行上下文，避免重启损失。对比 Frozen Harness、离线 Harness Evolution、Harness Scaling 三类基线；在相同测试时间预算下评估 speedup 和模型成本效率。

**关键结果**：在 PerfRace 50 个测试任务上，BOXBOX 的 Speedup@4h 达 1.70x，最强基线为 1.54x；模型费用约 16.41 美元，低于 Harness Evolution 的 24.56 美元和 Harness Scaling 的 12.98 美元（但 Scaling 速度更低），在任务时间与成本效率上更优。

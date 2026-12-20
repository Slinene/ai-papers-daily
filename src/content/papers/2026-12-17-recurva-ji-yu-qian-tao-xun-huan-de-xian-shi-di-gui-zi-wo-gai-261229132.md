---
title: 'Recurva: Explicit Recursive Self-Improvement via Nested Loops'
title_zh: Recurva：基于嵌套循环的显式递归自我改进基础设施
authors:
- Yilong Xu
- Zilin Wang
- Hangyu Ran
- Shuangjie Fan
- Zhuang Yu
- Minrui Xu
- Jiaqi Yuan
- Haochen Tan
- Zhong-Zhi Li
- Chang Shu
affiliations:
- HKUST(GZ)
- Ant International
- CityU
- UCAS
- University of Cambridge
arxiv_id: '2612.29132'
url: https://arxiv.org/abs/2612.29132
pdf_url: https://arxiv.org/pdf/2612.29132
published: '2026-12-17'
collected: '2026-12-20'
category: Training
direction: 递归自我改进 · 嵌套循环基础设施
tags:
- Recursive Self-Improvement
- Self-Improvement
- Harness Optimization
- Evaluation
- Infrastructure
one_liner: 提出 Recurva 基础设施，用嵌套循环与密封评估分离实现可诊断的递归自我改进
practical_value: '- 将「方法可见反馈 X」与「密封评估 Y」彻底分离：在线调 prompt、调 harness 或搜参数时只用 X 快速迭代，最终用密封任务做
  gate，避免同一份反馈反复使用导致的泛化失真；推荐系统离线实验可保留一组不参与调优的线上分桶作为最终判据。

  - 采用分层资源核算和不可变快照：每次自我改进实验都记录状态、预算、任务版本与事件日志，当线上指标波动时能归因是模型/harness 变化还是流量/评估变化，适合复杂
  Agent 链路的迭代调试。

  - 两层 Harness² 结构可迁移到自动化 prompt/策略搜索：外层低成本任务快速生成候选改进机制，内层高成本密封任务复现验证，控制实验开销并过滤噪声。

  - 结论提示：当线上客观反馈缺失或 baseline 已贴近天花板时，自我改进很难显著提升；业务上应优先建设可信的离线代理指标，而非盲目投入 RSI。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：递归自我改进（RSI）常被宣扬但缺乏显式验证——任务性能提升无法区分系统能力变强还是改进机制变强，系统状态、任务和预算变化导致难以归因，且优化过程中消耗的反馈可能掩盖泛化不足。

**方法**：Recurva 是一个设计、执行、调试和审计 RSI 算法的基础设施。核心是算法无关的嵌套循环协议：每层封装一个自包含的自我改进循环，外层优化下层的改进机制，并通过执行该内层循环来评估候选机制。实现上通过模块化循环层分离方法可见反馈 X 与密封保留评估 Y，配合跨层嵌套策略、分层资源核算、不可变快照和持久事件日志。作为案例实例化 Harness²，一个两层 harness 改进算法。

**结果**：在 CyberGym 上重现率从 28.47% 提升到 42.87%；但在 Harvey LAB 上无显著提升，因缺乏客观在线反馈且 baseline 提升空间有限。A/B 测试显示保留规则的过滤阈值位于测量噪声内，内层更新过拟合可见反馈而未能泛化到保留任务。该案例说明 Recurva 能把 RSI 从隐式期望转化为显式、可诊断的实验。

---
title: 'When Agents Make Sensitive Access Necessary: Credit Assignment for Least-Privilege
  Tool Use'
title_zh: 何时 Agent 使敏感访问成为必要：最小权限工具使用的信用分配
authors:
- Jun Zhang
affiliations:
- Institute of Information Engineering, Chinese Academy of Sciences
- University of Chinese Academy of Sciences
arxiv_id: '2612.50914'
url: https://arxiv.org/abs/2612.50914
pdf_url: https://arxiv.org/pdf/2612.50914
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: Agent 工具调用最小权限训练
tags:
- least privilege
- credit assignment
- tool use
- agent training
- preference learning
one_liner: 提出 EarliestBlame，通过回放定位失去无敏感访问完成路径的时点，分离预防与恢复偏好
practical_value: '- 在电商/广告 agent 调用内部 API（如用户画像、订单明细、报表聚合）时，可借鉴 EarliestBlame 思想：不要对最终敏感访问直接惩罚，而是回放工具轨迹，定位到「错失无敏感完成路径」的
  action（如过早归档），只对该 action 施加负偏好。

  - 将偏好拆成「预防失去无敏感路径」和「失去后恢复」两部分，避免训练时因奖励稀疏导致 agent 放弃必要的恢复动作，可迁移到推荐 agent 的容错流程设计中。

  - 用于工具调用序列的 RL 训练时，可通过 replay 构建对比轨迹，识别关键顺序错误，这比单纯用最终结果做 trajectory-level 偏好更精细，适合高成本
  API 调用场景下的信用分配。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**
LLM agent 在执行任务时，可能因工具调用顺序不当而把本可避免的敏感数据访问变成必需。例如先归档再查报表，导致必须打开备份中的学生记录。若直接惩罚最终的敏感读取，会抑制完成任务所需的恢复动作；若只审核单步读取是否必要，又会放过导致访问的时序错误。核心问题是：在任务执行过程中，哪个决策（action）真正使敏感访问成为必要？

**方法关键点**
提出的 EarliestBlame 机制通过回放工具执行轨迹，识别「仍可无敏感访问完成任务」的最晚时点，即在该时点之后，无敏感访问的完成路径已不可恢复。基于此构造两类分离的偏好：一类用于预防「过早破坏无敏感完成路径」的动作；另一类用于奖励在失去路径后正确的恢复行为。这样避免了对单一轨迹的粗粒度奖励/惩罚。

**关键结果**
在 41 个模拟工作流（三步调用、仅用聚合数据）中，六个模型里有四个在至少 22 个案例中在保存聚合前销毁了源数据。在 173 个任务、三个训练种子上，相对轨迹偏好学习，EarliestBlame 使 Qwen2.5-14B 在「无避免访问的完成率」上提升 9.8 个百分点；Ministral-3-8B 下降 1.2 点。Ministral 的过早关闭从 26 次降至 0，但敏感访问仍为 14 次，原因是模型在获得足够证据后才打开记录。

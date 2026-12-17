---
title: 'Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation'
title_zh: Sage Evolve：基于黑盒动态观测的自我进化框架
authors:
- Guangran Cheng
- Youqing Fang
- Xincong Hu
- Lingkai Kong
- Xintian Shen
- Hanyu Sun
- Yanan Sun
- Yinhao Tang
- Yue Wu
- Yicheng Xu
affiliations:
- Shanghai Artificial Intelligence Laboratory
arxiv_id: '2612.24800'
url: https://arxiv.org/abs/2612.24800
pdf_url: https://arxiv.org/pdf/2612.24800
published: '2026-12-14'
collected: '2026-12-17'
category: Training
direction: 自进化后训练 · 黑盒动态评估
tags:
- self-evolving
- black-box evaluation
- post-training
- MoE
- long-context
- capability gap
one_liner: 提出双循环自我进化框架，用黑盒动态评估驱动模型迭代，35B MoE 在长上下文等基准显著提升
practical_value: '- 评测体系可直接借鉴黑盒动态题库思路：在推荐/Agent 评估中建立动态样本池与版本化存档，加入固定锚点监控指标漂移，用因果一致性检查发现数据泄漏或评测作弊。

  - 实验树记忆（experiment-tree memory）适合管理电商模型高频迭代：把每次训练/评测的诊断、数据变更、超参选择组织成树状结构，支持回溯、分支对比和最优路径复用。

  - 严格数据门控与跨轮技能蒸馏可迁移到推荐系统增量训练：每次只引入通过质量门槛的新数据，并将上一轮学到的能力蒸馏到新模型，缓解灾难性遗忘。

  - 黑盒隔离思想可用于 Agent 能力评估：评估集对训练方不可见，动态生成任务并定期更新能力矩阵，避免 Agent 针对固定评测集过拟合。'
score: 7
source: huggingface-daily
depth: abstract
---

## 动机
静态且公开的基准容易饱和，导致过拟合和刷分，自我进化后训练的核心难点在于评估能否持续暴露真实能力缺口。

## 方法关键点
Sage Evolve 采用双循环架构：优化循环与动态能力观测循环分离。评估组件 Sage Atlas 独立于训练反馈演进，防止泄漏和博弈。具体将评估从固定测试转向动态题库、从单一基准转向能力矩阵、从白盒暴露转向黑盒隔离，并辅以因果一致性检查、固定锚点和版本化存档。执行侧通过实验树记忆管理诊断与迭代，配合严格数据门控和跨轮技能蒸馏。

## 关键结果
在 35B 参数 MoE 模型（3B active）上，Sage-Evolve-35B-A3B 超越多代基线，能力迁移到公开基准：RULER 128K 达 97.8，MRCR v2 256K 达 95.8，IFBench 达 84.2，显著优于 Qwen 系列多代模型。

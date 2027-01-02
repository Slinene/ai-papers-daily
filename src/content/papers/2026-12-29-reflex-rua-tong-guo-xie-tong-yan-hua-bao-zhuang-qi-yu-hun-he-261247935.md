---
title: 'Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers
  and Mixture-of-Policies'
title_zh: Reflex-RUA：通过协同演化包装器与混合策略实现快速低成本的机器人使用智能体
authors:
- Weifeng Lin
- Xuecheng Wu
- Ruiqi Yan
- Chaojun Ni
- Haotian Hou
- Ganlong Zhao
- Yuning Zhang
- Yufei Liu
- Hao Li
- Huangxuan Lin
affiliations:
- MMLab, CUHK
- Shanghai Jiao Tong University
- Peking University
- ACE Inc.
arxiv_id: '2612.47935'
url: https://arxiv.org/abs/2612.47935
pdf_url: https://arxiv.org/pdf/2612.47935
published: '2026-12-29'
collected: '2027-01-02'
category: Agent
direction: 机器人Agent快慢混合策略优化
tags:
- Robot Use Agent
- Mixture-of-Policies
- World-Action Model
- VLM Wrapper
- Recursive Co-Evolution
- Cost Reduction
one_liner: 用快慢混合策略与轻量VLM包装器，在保持成功率的同时大幅降低机器人Agent的API成本与延迟
practical_value: '- 快慢混合路由：线上Agent可将高频常规操作分给轻量策略或缓存模型，VLM只在异常、卡点或高精度步骤介入；类似推荐重排的two-stage或fallback机制，能大幅压缩API成本与RT。

  - 轻量VLM wrapper：引入advisor把用户/上游任务改写成in-distribution phrasing，降低大模型重试与指令不匹配；对应搜索/导购Agent可做query标准化，减少大模型调用次数。

  - fast judge在线监控：用一个小模型判断执行是否正常，只在必要时唤醒System 2；推荐/Agent系统可用轻量判别器做在线质量/异常检测，减少全量大模型校验。

  - 离线递归co-evolution：用外部诊断Agent复盘失败，并回放数据飞轮重训wrapper/judge；推荐/Agent系统可建立自动化失败诊断+样本回流，持续优化小模型与路由策略。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：Robot Use Agents依赖VLM逐步控制，调用开销大；现有分层快慢系统存在指令不匹配、频繁VLM校验、新场景恢复差。

方法：提出三部分设计。一是快慢混合策略，将常规操作路由到ReflexWAM（基于1.56M细粒度子任务训练的世界-动作模型），慢速VLM 3D分支负责错误恢复、卡点与精度关键步骤。二是可学习wrapper：两个轻量VLM中，advisor提供in-distribution子任务表述以减少代价高昂的重试，fast judge在线监控执行，仅在必要时唤醒System 2。三是离线递归co-evolution：外部Agent诊断失败并改进harness策略与诊断流程，闭环绕行数据飞轮重训两个wrapper模型。框架提供Turbo和Flash两种模式，Turbo由System 2决定分支选择，Flash默认快速分支、仅在错误/失败/卡点时转向慢分支。

结果：在RoboDojo上，Turbo成功率80.1%、progress score 83.5，API成本较RoboProbe降86.9%、较HexaShell降31.9%；Flash成功率71.5%、progress score 77.6，较HexaShell API成本降69.7%、运行时间降31.6%。

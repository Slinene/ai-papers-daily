---
title: 'Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution
  Feedback'
title_zh: Obs2Act：从结构化执行反馈共同演化可复用工具与任务经验
authors:
- Weiyao Zhang
- Guojin Zhong
- Yue Han
- Qirong Wen
- Yunbo Tao
- Shikun Yang
- Conghan Yue
- Xingsong Ye
- Zhineng Chen
affiliations:
- Institute of Trustworthy Embodied AI, Fudan University
arxiv_id: '2612.40783'
url: https://arxiv.org/abs/2612.40783
pdf_url: https://arxiv.org/pdf/2612.40783
published: '2026-12-23'
collected: '2026-12-28'
category: Agent
direction: 具身智能 Agent 工具与记忆协同演化
tags:
- Embodied AI
- Tool Learning
- Memory
- Execution Feedback
- LLM Agent
- Self-Checking
one_liner: 提出 Obs2Act 框架，将策略文本记忆与可自检感知工具协同演化，提升机器人操作成功率并显著降低 token 消耗
practical_value: '- **紧凑状态传递替代原始多模态历史**：用结构化 Blackboard 记录每个子任务的目标、观察、决策、动作和验证结果，只向前传递状态摘要而非完整图像序列。在多轮推荐/搜索
  Agent 中可借鉴，用关键状态槽位替代全量对话和特征日志，降低上下文 token 数并保留归因能力。

  - **程序化工具封装感知逻辑**：将感知能力（如 3D 几何计算、接触条件判断）封装成可执行、自校验的工具，失败后可单独修复或替换，避免每次都重新生成不可靠的感知代码。适用于需要确定性计算的环节（如价格校验、库存判断、图片特征提取），可直接用
  function calling 落地。

  - **分离策略记忆与感知工具**：高层任务策略用文本记忆积累，底层感知用程序化工具沉淀，复盘时区分规划错误和感知缺陷。对生成式推荐/Agent 系统，可将业务规则和高层排序策略放在
  LLM 侧，把精确计算、过滤、校验固化到工具中，提升系统稳定性。

  - **无参数更新的经验积累机制**：通过工具和记忆的演化而非模型微调来改进跨任务性能，便于生产环境快速迭代，适合需要频繁调整策略、但模型训练成本高的推荐/电商
  Agent 场景。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有 agentic 方法大多把过去轨迹总结为文本，但感知和控制原语保持固定，无法计算 3D 几何或跨视觉、触觉、力反馈的接触条件。长程操作中，原始多轮视觉日志会膨胀上下文，且难以判断失败来自上游规划还是局部感知缺陷。

**方法关键点**：Obs2Act 按功能分离执行经验：文本记忆存储任务策略，可自检的可执行工具承载感知能力。执行时，共享 Blackboard 记录每个子任务的目标、关键观察、决策、动作和验证结果，只传递紧凑状态线索，不传多图像历史。每轮结束后，回顾机制追踪这些记录，将规划误差提炼为文本经验，并引导工具制造者整合或修复感知工具。

**关键结果**：在三个真实机器人任务中，三轮协同演化使总体成功率比文本记忆基线提高 40 个百分点，摊薄到每个成功试验的 token 消耗下降 44.3%。冻结后，演化出的经验库在相机和物体位移下保持鲁棒，零样本迁移到未见过的视觉触觉任务，并使 Qwen3.8 Flash Next 在接触密集插入任务上成功率提升 60 个百分点。结构化 Blackboard 交接还将上下文输入 token 减少 80% 以上，且不损失失败归因和遮挡状态准确性。结果表明，符号策略记忆与程序化感知耦合，能让 embodied agent 在无参数更新情况下积累并泛化操作技能。

---
title: 'WEDex: Can Frontier Models Control Two Dexterous Hands in the Real World?'
title_zh: WEDex：前沿模型能否控制现实世界中的双灵巧手？
authors:
- WorldEngine AI Inc.
- Boqian Li
- Changhao Song
- Jieyu Zhao
- Haonan Chang
- Jiawei Yang
- Di Huang
- Yue Wang
affiliations:
- WorldEngine AI Inc.
arxiv_id: '2612.40532'
url: https://arxiv.org/abs/2612.40532
pdf_url: https://arxiv.org/pdf/2612.40532
published: '2026-12-23'
collected: '2026-12-26'
category: Eval
direction: LLM/Agent 真实机器人操作基准评估
tags:
- benchmark
- LLM
- robot control
- multimodal
- tool use
- evaluation
one_liner: 构建真实世界双手机器人操作基准，评估7个前沿模型，最佳成功率仅45.2%
practical_value: '- 评估 Agent 可靠性时，不能只看单次成功：WEDex 显示最佳模型在 22 个任务中至少成功一次，但只有 5 个任务在
  10 次重复中全部成功，业务部署前需做重复性/稳健性测试。

  - 工具调用需要硬约束与校验：harness 对每个 motion 检查 CAD 模型和限位，并在执行后回报实测误差，类似推荐/电商 Agent 中调用商品 API
  后校验返回字段与预期是否一致，防止无效动作链。

  - 模型自报“完成”信号不可信：Claude Opus 5.5 在 33 个任务中错误宣称完成 14 次，而 GPT-6.3 Astra 只有 5%，评估 Agent
  完成状态时需要外部规则或人工校验，不能依赖模型自我判断。

  - 最高推理设置不总是最优：两个模型在最高 reasoning 下大部分时间等待回复且成功率更低，业务中需在推理深度与延迟/成功率之间做权衡，避免盲目开启最强推理。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：现有 LLM 基准多停留在模拟或简单操作，缺乏真实世界双手灵巧操作的评估。WEDex 旨在用统一 harness 检验前沿多模态模型在真实机器人控制上的能力。

**方法关键点**：
- 真实双臂机器人，两只五指手（各 20 关节），头部相机 + 两手腕相机，每步输入三张图像和文本状态报告。
- 模型回复 1–6 个工具调用（最多一个 motion），如 `move_palm`、`shape_hand`，harness 根据 CAD 模型校验每个 motion，执行后回报实测状态。
- 7 个前沿模型，各自最高推理设置，33 个任务，4,305 次试验，人工按步骤 rubric 打分。
- 消融：去除深度感知、去除校准、去除手部姿势库，对比 19 个核心任务成功率。

**关键结果**：
- 全 harness 最佳模型 GPT-6.3 Astra 成功率 45.2%，最弱 4.8%。
- 重复试验不稳定：最佳模型解决 22 个任务至少一次，但只有 5 个任务在全部 10 次重复中成功。
- 超过 40% 的试验未完成任何 rubric 步骤；卡住最多出现在“持物作用于另一物体”的场景，如钥匙插入锁。
- 模型宣布任务完成时，Claude Opus 5.5 错误率 42%（14/33），Gemini 4 Neon 仅 3%，GPT-6.3 Astra 5%。
- 消融显示深度感知不降低成功率；去除校准额外降低 10.8pp；去除手部姿势库平均降低 6.8pp，但最佳模型不受影响。
- 更高推理设置在部分模型上反而导致更多等待时间和更低成功率。

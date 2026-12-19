---
title: 'PEAR-Go: Learning to Use Robots Efficiently'
title_zh: PEAR-Go：高效训练机器人使用智能体
authors:
- Zigeng Chen
- Zhenxiong Tan
- Ruonan Yu
- Xinchao Wang
affiliations:
- National University of Singapore
arxiv_id: '2612.29072'
url: https://arxiv.org/abs/2612.29072
pdf_url: https://arxiv.org/pdf/2612.29072
published: '2026-12-17'
collected: '2026-12-19'
category: Agent
direction: Agent 训练与推理效率优化
tags:
- Agent
- Reward Shaping
- Token Efficiency
- Context Dropping
- RL
one_liner: 用原子任务训练与思考配额奖励，大幅降低机器人智能体训练和推理成本并提升成功率
practical_value: '- 长程 Agent 任务拆成可验证原子子任务：在电商导购、多步搜索 Agent 中，把“找到符合偏好商品并生成推荐理由”拆成查询改写、候选召回、属性核对、文案生成等子任务，分别用规则或
  LLM-as-judge 校验；RL reward 从稀疏二值改为逐子任务可验证奖励，能显著提升样本效率。

  - 思考配额奖励：对生成式推荐/搜索 Agent 的推理链设置每轮 token 预算，超预算对成功信号打折扣，抑制过度反思，降低训练和线上成本。

  - 训练时跳过演示动作、从中间状态开始：在推荐对话/操作轨迹后训练中，不要学演示中的具体工具调用或中间结果，而是让策略从任意中间状态继续完成剩余子任务，提高泛化和数据利用率。

  - 上下文压缩：长会话 Agent 中，当子任务完成并校验通过后，删除该子任务的中间推理和图片/卡片等内容，仅保留最终结果和关键状态，可大幅降低 KV cache
  和 token 成本。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：机器人使用智能体（RUA）依赖通用推理模型，用二值成功奖励做强化学习效果好但训练成本高。成本高的根因有二：二值奖励无法区分接近成功与毫无进展的失败；也无法区分短推理成功与长推理成功，导致需要大量交互和 token 生成。

**方法关键点**：
- **Atomic-Task Training**：把演示沿轨迹切分为短且可验证的原子任务，每个原子任务有自己的指令和成功检查；策略可以从子任务中间状态开始练习，且不训练演示动作，缓解奖励稀疏和训练成本问题。
- **Thinking Allowance Reward**：只在思考超过每轮配额时对成功奖励打折，鼓励简洁推理，同时保留成功信号。
- **Action-aware Context Dropping**：推理时删除已完成子任务的推理过程和图像，缩短上下文，减少 token 与 KV cache 消耗。

**关键结果**：在 LIBERO 上，训练成本降低超过 80%，推理 token 成本降低 78%，成功率从 73.4% 提升到 76.5%；在零样本 RoboLab 基准上，推理 token 成本降低 80%，成功率从 20.4% 提升到 26.8%。

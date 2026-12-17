---
title: What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI
  Interaction
title_zh: 当下何以为重？多轮人机交互中的注意力错位解析
authors:
- Yang Liu
- Bo Wang
- Enxi Wang
- Luozhijie Jin
- Yuqian Yao
- Yikai Zhang
- Xiaojie Li
- Jianhan Liao
- Yuchen Ni
- Fengye Yuan
affiliations:
- Fudan University
- Shanghai Innovation Institute
- Beijing Normal University
arxiv_id: '2612.11568'
url: https://arxiv.org/abs/2612.11568
pdf_url: https://arxiv.org/pdf/2612.11568
published: '2026-12-06'
collected: '2026-12-17'
category: Agent
direction: 多轮人机交互中用户注意力预测与对齐
tags:
- attention alignment
- user attention prediction
- multi-turn dialogue
- LLM evaluation
- human-AI interaction
- personal agent
one_liner: 定义用户注意力预测任务与 40k 真实对话基准，揭示 LLM 难预测用户当下关注点，前置预测焦点可显著提升协作效率
practical_value: '- 对话式购物/客服 Agent 的回复生成中，将预测的高置信用户关注点前置到首句，可降低用户浏览成本并缩短交互轮数；论文实验显示前置精确焦点不改变文本即可显著提升任务完成率，可直接作为
  prompt 或生成策略。

  - 不要依赖 LLM 隐式判断用户注意力：其 top-1 hit rate 低于 46%，且准确率未随模型规模/能力提升而可靠增长。建议构建显式注意力预测模块，以用户后续回复中的焦点标注作为弱监督信号，训练轻量分类器或采用焦点回归头。

  - SFT 微调带来位置捷径和灾难性遗忘，提示在训练对话推荐/Agent 模型时需加入位置鲁棒性正则（如随机打乱焦点位置的数据增强）或使用 LoRA 冻结基座权重，避免模型仅拟合位置而非语义。

  - 用户画像、长期记忆等通用上下文扩展对注意力预测提升有限，架构上应将注意力预测与记忆系统解耦，独立优化，而非依赖通用 LLM 能力。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：多轮人机交互中，AI 回复往往内容准确却超出用户当下关注范围，用户需自行筛选重点，造成注意力错位、沟通摩擦和协作成本上升。

**方法关键点**：定义 User Attention Prediction 任务，构建 40,375 轮真实对话 benchmark，根据后续回复中的显式焦点评估模型是否能预测用户当前关注点。分析发现近半数轮次中用户焦点出现在回复中间而非结尾，post-focus 新内容主动采纳率低于 1%。控制多轮实验表明，限制单轮接收信息会降低任务成功率甚至导致协作崩溃；而将精确预测的焦点前置（不改变回复文本）可减少对话轮数并恢复完成率。

**结果**：所有评估 LLM 在 mid-response turns 上 top-1 hit rate 低于 46%，且准确率未随通用能力增强而可靠提升；用户画像、长期记忆、个人 agent 框架提升有限；SFT 捕获部分信号但引入位置捷径和灾难性遗忘。预测用户当下关注点仍是交互式 AI 的关键挑战。

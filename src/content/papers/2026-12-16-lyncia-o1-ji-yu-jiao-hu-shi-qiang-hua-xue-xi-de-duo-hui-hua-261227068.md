---
title: 'Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement
  Learning'
title_zh: Lyncia-o1：基于交互式强化学习的多会话心理咨询模型
authors:
- Shihao Xu
- Weiling Chen
- Zhenlin Zhang
- Xinying Zhang
- Mingcong Zuo
- He Hu
- Yuqi Zhang
- Yuting Yan
- Haiyang Geng
- Dongjie Tao
affiliations:
- Lyncia Lab
arxiv_id: '2612.27068'
url: https://arxiv.org/abs/2612.27068
pdf_url: https://arxiv.org/pdf/2612.27068
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: 交互式RL + 模拟客户训练心理咨询LLM
tags:
- Interactive RL
- Curriculum Learning
- Simulated Client
- Multi-session Dialogue
- LLM Fine-tuning
one_liner: 中文心理咨询模型，用模拟客户环境做交互式RL结合SFT，课程学习逼近顶尖闭源系统
practical_value: '- 构建带隐藏状态的用户模拟器进行交互式RL：在对话式推荐/客服Agent中，让策略模型在模拟环境中试错，补充SFT无法提供的策略-反馈闭环。

  - RL课程设计：渐进引入奖励标准、逐步增加用户难度、延长会话轮次、后加动态评分，比直接上复杂奖励更稳定。

  - 合成对话的规则化质量检查：检查格式、说话人交替、重复和技能标注，可复用于电商对话数据清洗和合成数据流水线。

  - 多会话状态建模：模拟客户隐藏状态控制后续披露，类似跨会话用户兴趣漂移，可借鉴到长程用户建模。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

动机：多会话心理咨询中，模型干预会影响客户后续披露，但SFT只模仿单轮回复，无法观察自身干预的长期效果。
方法：构建模拟客户，其隐藏状态随对话演化并控制披露；用模拟客户与咨询师代理合成多会话对话进行SFT，并检查格式、说话人交替、重复与技能标注。在此基础上，设计课程式交互RL：渐进引入奖励标准、提升客户难度、延长会话，最后加入动态评分。基座为Qwen3-Omni-30B-A3B。
结果：在Omni-PsyBench文本轨道，Lyncia-o1两位评审得分7.45和9.23，接近最高分Claude Fable 5.2（7.49/9.28）；在语音轨道，Lyncia-o1+Talker得分9.41，超过Claude Opus 5.5+TTS的9.16；PsychEval四量表均值7.85为所有评估系统最高。

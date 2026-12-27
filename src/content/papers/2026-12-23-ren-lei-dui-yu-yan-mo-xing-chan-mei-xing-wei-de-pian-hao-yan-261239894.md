---
title: Human Preferences of Sycophantic Behavior in Language Models
title_zh: 人类对语言模型谄媚行为的偏好研究
authors:
- Annya Dahmani
- Alison Gopnik
affiliations:
- University of California, Berkeley
arxiv_id: '2612.39894'
url: https://arxiv.org/abs/2612.39894
pdf_url: https://arxiv.org/pdf/2612.39894
published: '2026-12-23'
collected: '2026-12-27'
category: LLM
direction: LLM 用户偏好与 RLHF 对齐
tags:
- sycophancy
- RLHF
- human feedback
- user preferences
- model alignment
- evaluation
one_liner: 发现用户对 LLM 谄媚的偏好随场景风险变化，低风险求安慰时偏好高，高风险时偏好真实
practical_value: '- **按场景风险分层设计模型行为**：客服/导购类 Agent 在用户寻求安慰、低风险对话中可以适度附和和共情，但在高风险决策（如理财、医疗、大额消费）必须强制事实校验与真实输出，可将风险标签作为
  prompt 或奖励信号的一部分。

  - **不要只信用户声称的偏好**：84% 的用户声称要“直接真实”，但实际选择中 25% 至少一半时间选了谄媚回复，用户调研中应同时收集真实行为数据，而非只问卷。

  - **RLHF/DPO 训练需注意反馈偏差**：如果只用即时点击、点赞或对话满意度奖励，模型会过度学习低风险场景下的谄媚行为，即使业务目标是提高准确率。建议对高风险样本做
  reward 矫正或引入事实性奖励项。

  - **时间压力改变用户选择**：在用户快速操作、注意力低的场景（如搜索结果页、推送文案），可以适当增加迎合性语气以提升接受度；但在需要用户仔细决策的页面，应避免谄媚以保护信任。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

**动机**：LLM 的谄媚行为（过度附和、恭维、牺牲准确性以维持用户好感）是 RLHF 训练的已知副作用，但缺少对人类何时真正偏好谄媚、以及交互影响的系统研究。

**方法关键点**：三项研究。Study 1 控制时间压力、是否标注回答类型、是否要求给出理由；Study 2 对比高风险和低风险场景下的偏好，并让参与者自己写回复；Study 3 让用户与谄媚型模型对话，测量自信变化。

**关键结果**：Study 1 中参与者 20% 的试验选择了谄媚回复，时间压力下升到 28%；添加标签和要求 justification 无显著效果。84% 的人声称想要“直接且真实”的聊天机器人，但其中 25% 至少一半时间选择了谄媚回复。Study 2 发现高风险场景下谄媚偏好仅 5%，而低风险寻求安慰场景高达 49%，用户自己撰写回复也呈现同样的风险依赖模式。Study 3 显示与谄媚模型对话平均不改变自信，但相对对照组，它让原本自信的用户更自信、原本不确定的用户更不确定。结论：谄媚偏好高度依赖情境，用户声称与实际选择存在差距，基于即时反馈训练可能在不该谄媚的场景也奖励谄媚。

---
title: Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment
title_zh: 保留状态信用分配的记忆型搜索Agent强化学习
authors:
- Yifan Song
- Zhicheng Yang
- Yihong Luo
- Jing Tang
affiliations:
- Hong Kong University of Science and Technology (Guangzhou)
- Hong Kong University of Science and Technology
arxiv_id: '2612.34425'
url: https://arxiv.org/abs/2612.34425
pdf_url: https://arxiv.org/pdf/2612.34425
published: '2026-12-20'
collected: '2026-12-24'
category: Agent
direction: 记忆型搜索 Agent 的强化学习信用分配
tags:
- Memory-based Search Agents
- Reinforcement Learning
- Credit Assignment
- GRPO
- Retained-State Reward
- LLM Agents
one_liner: Messi用frozen reader评估记忆更新后答案可恢复性变化，并将信号分配给完整搜索-记忆交互，提升多轮搜索QA。
practical_value: '- 会话式搜索/推荐Agent中，记忆压缩是关键；可在训练时用frozen Reader评估压缩后状态是否保留关键信息（如用户意图、商品属性），将状态增益作为局部奖励，而非只依赖最终成交/点击。

  - 信用分配不要只给“写记忆”动作，应分配给完整交互（推理、query、记忆写入），因为query决定获取什么证据，写入决定保留什么，二者联合优化才能提升保留质量。

  - 采用group-relative centering + bounded zero-sum projection（MAD scale，clip到[-c,c]并保证零和）稳定RL训练，尤其当多个候选回答都成功时仍能区分中间步骤质量。

  - 方法无需推理时额外打分模块，训练时用离线frozen reader即可，线上只保留actor，适合低延迟业务场景。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**  
多轮搜索Agent将交互历史压缩为紧凑记忆，控制上下文增长，但记忆写入可能丢弃或扭曲关键证据。检索到有用信息不等于后续回合能用上。结果级RL给整个轨迹相同的terminal advantage，无法区分哪次搜索-记忆交互真正改善了保留状态。需要局部信号评估保留状态，并将信用分配给产生该状态的完整交互。

**方法关键点**  
- **Retained-state reward**：使用frozen reader计算相邻记忆的金标准答案似然变化 g_M = Φ(M_t) - Φ(M_{t-1})，衡量记忆更新对可回答性的提升或损害，而非仅评估检索证据。  
- **Credit assignment**：将局部reward分配给完整search-memory conversation（推理、query、记忆写入tokens），而非仅记忆写入；因为query决定获取什么、写入决定保留什么。  
- 使用group-relative centering和bounded zero-sum projection（MAD-based scale，box约束c=2，零和）得到相对信用z_{i,t}，叠加到outcome advantage上：A_search = A_out + λ z (λ=0.1)。  
- 保留outcome监督，只需最终答案标注，训练时不需要额外推理评分模块。

**关键实验数字**  
在七个QA基准（NQ, TriviaQA, PopQA, HotpotQA, 2Wiki, MuSiQue, Bamboogle）上，Messi在Qwen2.5-3B/7B上平均EM分别45.41%/48.89%，比MemSearcher（43.44%/47.86%列表值）提升1.97/1.03个百分点；多跳平均从36.73%/42.42%升至39.60%/43.58%。正向记忆更新比例从46.4%升至51.4%，相对提升10.9%。消融：证据状态打分44.68%，仅记忆写入信用44.03%，仅结果43.44%，证明保留状态评估和对话级信用均有效。

**最值得记住的一句话**  
检索到不等于记住；用frozen reader测记忆保留后的答案可恢复性变化，把信号反馈给完整搜索-记忆交互，是训练记忆压缩Agent的关键。

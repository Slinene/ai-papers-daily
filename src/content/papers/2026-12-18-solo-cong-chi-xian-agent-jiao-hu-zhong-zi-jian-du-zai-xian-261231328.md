---
title: 'SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions'
title_zh: SOLO：从离线 Agent 交互中自监督在线策略强化学习
authors:
- Ethan Mendes
- Syrine Belakaria
- Alan Ritter
- Jennifer Neville
- Jihoon Tack
affiliations:
- Microsoft Research
- Georgia Institute of Technology
arxiv_id: '2612.31328'
url: https://arxiv.org/abs/2612.31328
pdf_url: https://arxiv.org/pdf/2612.31328
published: '2026-12-18'
collected: '2026-12-21'
category: Agent
direction: LLM Agent 离线轨迹自监督 RL
tags:
- LLM agents
- offline RL
- self-supervised learning
- on-policy RL
- trajectory corruption
one_liner: 把离线 agent 轨迹改造成检测被替换动作/观测的自监督任务，用 on-policy RL 训练环境动态推理，无需构建或运行环境
practical_value: '- 电商导购/客服 Agent 可以直接利用历史会话日志：随机把某次点击、回复或状态替换成同批次内其他动作，让模型判断哪些位置被替换，用
  exact match 作为奖励做 RL。这不需要额外 simulator，就能增强模型对用户状态转移和环境反馈的因果理解。

  - 在缺少可验证 reward 的推荐/操作场景，可以用轨迹自监督任务替代在线环境，把 RL rollout 压到单步文本推理，大幅降低训练成本；适合已有大量埋点日志但难建高保真环境的业务。

  - 失败轨迹不要丢弃：将 terminal reward 作为 condition 输入，让模型同时从成功和失败会话中学习反事实差异，比只克隆成功样本泛化更好。对应电商中利用未成交/低转化会话提升策略鲁棒性。

  - 先做 SOLO 式离线自监督 RL 再接在线 RL 或 SFT，可以加速后续学习并缓解多业务域顺序训练中的灾难性遗忘；适合多个业务线共用底座 agent。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

**动机**
在线 RL 训练 LLM Agent 依赖环境构建与运行，高保真环境昂贵、存在 sim-to-real gap，且奖励稀疏。离线交互轨迹容易从部署日志获取，但行为策略未知，BC 等方法只模仿行为、难以泛化。需要在无环境条件下，从轨迹中学习环境动态。

**方法关键点**
- 借鉴 ELECTRA，对离线轨迹中的动作或中间观测按概率 α 随机替换为同轨迹内 plausible alternatives，保持 prompt 和终止观测不变。
- 策略输入被破坏的轨迹 + 原始轨迹的 terminal reward，单步输出每个动作/观测“是否被替换”的标签序列；奖励为 exact match，辅以格式奖励。
- 用 on-policy RL（DAPO/GRPO）优化，无需环境交互；按轨迹长度做 curriculum，避免长轨迹早期无学习信号。
- 评估时用 reward=1 条件策略生成成功动作。

**关键实验**
在 WebShop、Sokoban、Terminal-Bench Lite/2.1 上，SOLO 优于 BC、BC+WM，且差距随难度增大：Sokoban very hard 超最佳 BC 基线 37 点；WebShop 新导航任务 BC 掉到 0%，SOLO 达 66.8%。SOLO 初始化在线 RL 后 Sokoban 学习快 2.1 倍，且失败轨迹可进一步提升（WebShop ID 36.3→40.5）。在 Terminal-Bench Lite 上，SOLO 用一半采样次数达到 base 模型 pass@8；Qwen-3.5-27B 和 gpt-oss-20B 均有提升。替换检测优于 jigsaw 和 next observation prediction。

**最值得记住的一句话**
让模型学会推理环境动态，而不是克隆行为策略，才是离线轨迹数据发挥泛化价值的关键。

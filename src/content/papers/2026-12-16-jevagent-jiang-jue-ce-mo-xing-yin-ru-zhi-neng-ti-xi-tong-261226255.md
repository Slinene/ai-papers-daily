---
title: 'JevAgent: Bringing Decision Models into Agent Systems'
title_zh: JevAgent：将决策模型引入智能体系统
authors:
- Tao Zhang
- Ziqi Zhang
- Zongyang Ma
- Kang Rong
- Yuxin Yang
- Nian Liu
- Bing Li
- Chunfeng Yuan
- Dongnuan Cai
- Yifan Sun
affiliations:
- Institute of Automation, Chinese Academy of Sciences
- University of the Chinese Academy of Sciences
- Tencent
- Renmin University of China
arxiv_id: '2612.26255'
url: https://arxiv.org/abs/2612.26255
pdf_url: https://arxiv.org/pdf/2612.26255
published: '2026-12-16'
collected: '2026-12-17'
category: Agent
direction: Agent 系统1决策 · 单前向选择
tags:
- Agent
- Decision Model
- Vision-Language Model
- Reinforcement Learning
- GUI Agent
one_liner: 首次用 Jev 单次前向替代 LLM 链式推理做智能体动作选择，兼顾速度与长程任务表现
practical_value: '- 将交互式 Agent 的“动作生成”改为“候选动作打分”：用 VLM 替换词表头为线性决策头，单次前向即可选出下一步动作。对电商导购、广告投放/优化、搜索
  GUI 自动化等低延迟场景，可先把高频动作做成离散候选集（点击、输入、搜索、加购等），用日志/专家轨迹训练动作打分器，避免逐 token 解码。

  - 复用三阶段训练管线：通用视觉语言理解预训练 → 单步专家决策模仿 → 任务级奖励 RL。这个顺序能先获得基础场景理解，再适配业务流程，最后用稀疏任务奖励优化长程策略；对电商
  Agent 的选品、搜索 query 改写、多步操作任务可直接迁移。

  - RL 阶段对决策步做 importance sampling 降低策略更新计算成本，适合长轨迹且奖励稀疏的任务；在广告投放、会话式推荐等 reward 定义清晰的场景，能用更少算力做策略迭代。

  - 注意该方法依赖可枚举动作空间；若业务 Agent 需要开放式文本输出，可保留生成分支，仅对高频/关键决策步骤切换为打分式选择，兼顾灵活性和延迟。'
score: 7
source: arxiv-cs.CV
depth: abstract
---

**动机**：现有 Agent 系统多为 System 2 式，依赖 LLM 逐 token 生成 CoT 再预测下一动作，序列生成延迟限制其用于需快速响应的交互任务。

**方法关键点**：JevAgent 首次将 Jev 用于交互环境下一动作选择，通过单次前向模拟 System 1 决策。构建 Jev 时将预训练 VLM 的词汇预测头替换为线性决策头；随后在通用视觉语言理解任务上微调获得初步决策能力，再用专家轨迹的单步决策训练适配交互任务；最后用任务级奖励做强化学习提升长程动作序列选择，并对决策步做重要性采样降低策略更新计算成本。

**关键结果**：在 BALROG 六款游戏中四项排名第一，在 AndroidControl 步级准确率和 AndroidWorld 任务成功率上超过领先移动 GUI agent。

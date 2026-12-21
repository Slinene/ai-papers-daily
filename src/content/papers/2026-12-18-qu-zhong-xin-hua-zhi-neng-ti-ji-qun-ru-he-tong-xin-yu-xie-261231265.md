---
title: 'Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?'
title_zh: 去中心化智能体集群如何通信与协调？
authors:
- Haizhou Shi
- Srijan Bansal
- Zeyu Liu
- Shrey Pandit
- Yiran Zhao
- Yang Li
- Jiayu Wang
- Shafiq Joty
- Semih Yavuz
affiliations:
- Salesforce AI Research
arxiv_id: '2612.31265'
url: https://arxiv.org/abs/2612.31265
pdf_url: https://arxiv.org/pdf/2612.31265
published: '2026-12-18'
collected: '2026-12-21'
category: MultiAgent
direction: Agent 多智能体通信与协调机制
tags:
- Agent Swarm
- Multi-Agent
- Coordination
- Communication
- Workspace
- Token Efficiency
one_liner: 系统解耦通信、工作区与集成机制，发现多智能体增益取决于任务余量，组织规则常比通信丰富度更重要
practical_value: '- 多智能体做并行生成/评估时，不要只加 agent 和通信通道；优先设计共享工作区、owner claim、standup plan
  和 stop vote，可降低 33%-50% token 且基本不损效果。对应电商文案生成、广告素材并行提案、搜索 Query 改写候选池等场景。

  - 用强模型作为通信代理（WHEN/HOW）对弱模型 swarm 提升显著（约 +27pp），但对强模型 swarm 收益有限且带来额外成本；适合为低能力模型代写通信内容或做通信时机决策，而非全面接管。

  - 评估多智能体系统建议采用 adjusted-horizon accounting，按模型调用参考成本而非 wall-clock 计时，减少服务负载波动对 AB
  测试或离线评测的干扰。

  - 并行探索不会自动累积为最终收益，需显式检测 adoption and advance，否则只是浪费算力；在推荐/搜索候选生成中应设置明确的 merge/采纳规则，保证多路结果能汇聚为最终提交。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

动机：Agent swarm 被期望通过并行探索、相互验证和累计协作来扩展 inference-time compute，但何时优于单 agent、哪些设计有效仍不清楚。现有系统各自绑定通信协议、工作区与集成机制，难以解耦。

方法关键点：
- 系统对比 2 个前线模型（GPT-6-Luna、GLM-5.3-Flash）和 2 个开放权重模型（Qwen3.8-27B、Qwen3.5-9B），swarm 规模 n=1/4/8，覆盖 ProgramBench、NL2RepoBench、Doc2RepoBench、Terminal-Bench 2.1、TB-Lite 五个基准；同时使用 Agensh 与自建 SimSwarm 两套 harness。
- 提出 adjusted-horizon accounting，按输入/输出长度从串行请求校准表中计算参考成本，替代受负载影响的 wall-clock 延迟，以公平比较不同规模 swarm。
- 消融三种嵌套通信配置：PR-only、PR + Board、Full（PR + Board + Direct）；并对比共享工作区与隔离工作区。
- 用确定性规则检测三种预期协作模式：并行独立开发、流水线验证、并行竞争探索。
- 引入强模型通信代理：WHEN 决定是否通信、HOW 代选工具/接收者/消息内容、WHEN+HOW 联合；并测试显式工作委派：ownership by first claim、standup plan 与 stopping vote。

关键结果：
- 八 worker 的 Qwen3.8-27B 在 TB2.1 和 NL2RepoBench 上较单 worker 分别提升 54% 和 32%，而 GLM-5.3-Flash 仅 19%；增益与单 worker 剩余任务空间高度相关。
- 流水线验证出现于不到 9% 的任务；竞争文件版本最多出现在 77% 的任务，但采纳优胜版本并继续贡献最多仅 21%；最大贡献者持有 44%-85% 的最终代码。
- 限制前线 swarm 到 PR-only 通信，平均分变化不超过 3pp；共享工作区在 ProgramBench 上可把 GPT-6-Luna 的八 worker 得分从 19.1% 提到 37.9%。
- 强模型通信指导对 Qwen3.5-9B 在 TB-Lite 上提升约 27pp，但对 27B 和前线模型收益有限甚至负向。
- 显式 ownership 和 stopping vote 使 token 消耗降低 33%-50%，成功率基本不变。

最值得记住的一句话：有效的 swarm 扩展需要的不是更多 agent 或更丰富的通信，而是将并行努力转化为持久累积贡献的组织机制。

---
title: 'S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor'
title_zh: S1bylSense：以 System 1 作为计算投资方的递归验证器改进
authors:
- Yifei Xu
- Rakshanda Agarwal
- Leonardo de Oliveira Nunes
- Emre Kıcıman
- Ranveer Chandra
- Tusher Chakraborty
affiliations:
- Microsoft Frontier Tuning
arxiv_id: '2612.39510'
url: https://arxiv.org/abs/2612.39510
pdf_url: https://arxiv.org/pdf/2612.39510
published: '2026-12-23'
collected: '2026-12-24'
category: Agent
direction: Agent 验证器生成 · 计算分配
tags:
- verifier generation
- System 1
- compute allocation
- adversarial probing
- agent evaluation
- AutomationBench
one_liner: 将无 ground truth 的验证器生成形式化为计算投资问题，用校准 S1 模型做计算投资者驱动 S2 探索与对抗探测
practical_value: '- 在 Agent 评估 / 业务规则校验链路中，把便宜的 S1 决策模型当“计算投资者”而不是 S2 替代品：S1 只基于客观证据池（任务、当前规则、环境观察）输出校准分数，按可解释阈值决定是否继续投入昂贵
  S2 探索；S1 不要看 rollout 和 S2 推理文本，避免从众与 tone sycophancy。适合商品合规、营销文案规则、广告审核等无 ground
  truth 场景。

  - 用“对抗探测”扩展 verifier 覆盖：先让 guided agent 以最小努力满足当前所有 verifier，同时跳过未验证要求；暴露的失败轨迹就是下一轮新增规则的来源。电商推荐/搜索评估中可借鉴：用现有评测脚本反推盲点，挖掘隐性业务约束。

  - 可执行 verifier 优先于自然语言 rubric：在 stateful 环境里，executable verifier 直接查 terminal state，判别力和成本都优于
  LLM-judge rubric；在线判分零边际成本。Agent 任务应尽量把检查编译成确定性脚本，而不是每次 LLM 打分。

  - 路由/级联模型选型看 Brier/校准和分辨率，不要只看 accuracy：论文证明计算投资 regret 与 calibration error + resolution
  gap 成正比。做 S1/S2 分流或 query 路由时，应优先选 proper scoring 且置信度分布不极端塌缩的 S1 模型，而不是端到端准确率更高但置信度极端化的模型。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

**动机**：自主 Agent 在 RL、test-time scaling、数据合成和评估中都依赖可执行 verifier，但 open-ended 任务缺乏 ground truth，手工编写不 scale。无 GT 生成 verifier 面临两个耦合难题：soundness，验证器不能把轨迹伪影当成任务要求；coverage，要覆盖隐藏失败模式。soundness 需要主动探索环境，但均匀深度探索每个候选 verifier 又昂贵且可能造成 overthinking。

**方法关键点**：
- 将 grounding 形式化为 compute-investment 问题：设 p 为当前 verifier 已是最优的概率，预期单轮收益 g(p)=a(1-p)-b p；最优策略按阈值投资。理论证明投资 regret 由 E|p-^p| 控制，Brier 分解显示 calibration error + resolution gap 决定跨阈值回报，而非 standalone accuracy。
- S1bylSense 三个组件：Verifier Proposal 从任务上下文/沙箱/后续 probing rollout 起草 atomic executable verifier；Iterative Grounding 中 S1 只读客观 Evidence Pool 输出校准分数，与 S2 的 provisional decision 通过可解释阈值 θ+ / θ− 组成 Investment Gate，决定是否继续 S2 沙箱探索、修改并 accept/reject；Adversarial Probing 让 guided task agent 以最小努力通过当前所有 verifier、跳过未验证要求，暴露下一轮可写 verifier 的盲点。
- S1 不看 rollout 和 S2 reasoning prose，只做 compute investor；S2 做 explorer/decider。

**关键实验**：在 AutomationBench 全部 6 个 enterprise domain、600 task 上对比 CodeT、CTT、RRD、Veritas 等。S1bylSense BoN selection 53.93%，ROC-AUC 77.7%，guided completion 55.49%（+10.15pp vs base 45.33%），build cost $1.70；超过最强 baseline Veritas guided completion 52.36%。Ablation：去掉 grounding 使 BAnorm 从 +37.3 跌到 +14.3；S2 当 investor 全面劣化；S1 投资在更低成本下达到或超过 fixed-max grounding。

**最值得记住**：分配 compute 给 grounding 时，置信度的校准和分辨率，而不是单独的决策准确率，决定投资回报。

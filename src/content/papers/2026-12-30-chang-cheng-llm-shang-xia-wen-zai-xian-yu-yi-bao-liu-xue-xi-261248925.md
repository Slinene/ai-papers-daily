---
title: 'Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts'
title_zh: 长程 LLM 上下文在线语义保留：学习该留下什么
authors:
- William Watson
- Nicole Cho
affiliations:
- Carnegie Mellon University
- Independent
arxiv_id: '2612.48925'
url: https://arxiv.org/abs/2612.48925
pdf_url: https://arxiv.org/pdf/2612.48925
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: LLM Agent 长记忆在线保留策略
tags:
- LLM Memory
- Online Retention
- Hindsight Learning
- Set Transformer
- Slate-Aware
- Agent
one_liner: SAVOR 用 slate 级结对启发式学习在线记忆淘汰策略，在多基准上超越固定启发式与零样本 LLM 评分器
practical_value: '- 借鉴 slate 级淘汰评分：做用户长期画像、会话记忆或素材库的 bounded 保留时，不要独立给每条 memory 打分，而是把当前
  B+1 个候选一起送入 permutation-equivariant set encoder（如 Set Transformer），让每个删除候选依赖整张 slate；多事实任务下互补证据尤其重要。

  - 训练信号构造：若有未来任务/转化标注，可用 one-step hindsight 构造 pairwise removal preference：对每个状态采样
  K 个 bootstrap future task，比较各后继 slate 的 coverage，用 Bradley-Terry 训练，并加 quantile
  pinball 辅助头；线上只需 CPU 8–12ms 的 scorer。

  - 评估必须 closed-loop：离线 hindsight action accuracy 高不代表在线 rollout 好；训练时监督所有 removal
  而非仅 reference action，能显著缓解 reference-to-learner state shift，在 PerLTQA 上 gap-closed
  提升 0.126。

  - 多场景联合训练且不喂场景 ID，可使同一模型在稀疏 evidence 时 gatekeeping、稠密 evidence 时 curation；电商/广告中不同
  session、类目的事件密度差异大，单一 specialists 很容易负迁移。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

动机：
Long-horizon LLM agent 会不断累积交互历史，但 active context 有限；在不知道未来任务时就必须决定哪些记忆保留、哪些淘汰。已有工作多关注记忆表示与 recall（RAG），而 retention 本身更接近带预算的在线选择问题。难点在于：后果延迟显现；任务的 all-support coverage 具有 supermodular 性质，单条记忆的价值依赖同 slate 里的互补记忆；早期错误会改变后续状态并逐步放大。

方法关键点：
- 把保留问题转化为删除选择：容量 B 满时，候选集 Ct = St ∪ {xt}，动作从 B+1 个候选中删除一个；删新到达等价于拒绝，删 incumbent 等价于替换。
- SAVOR 用 7 层 Set Transformer 对 B+1 个候选及最近 20 条 off-slate history token 做 permutation-equivariant 编码，removal head 在整张 slate 上下文中给每个候选打删除分。
- 训练采用 one-step hindsight：参考轨迹事后对每个状态采样 K=32 个 bootstrap future probes，比较每个删除后的后继 slate coverage，得到 pairwise preference；用 Bradley-Terry ranking loss 加 quantile pinball loss 训练。
- 不只监督 reference action，而是对所有 removal 做偏好监督，以缓解 reference-to-learner state shift。

关键实验与结果：
在 LoCoMo、PersonaMem-v2、PerLTQA 上，固定最强启发式分别是 MMR、LIFO、FIFO，说明没有单一规则可靠。SAVOR-Joint 在 test 上分别达到 gap-closed Γ = 0.378 / 0.393 / 0.594（Random=0，Oracle=1），超过最佳启发式 19.3 / 1.6 / 23.2 点，超过最佳 Gemini rater 14.1 / 2.9 / 79.6 点。消融显示 candidate-to-candidate attention 在 PerLTQA 上从 0.497 掉到 -0.005；只训练 reference action 会提高离线精度但损害 closed-loop rollout。

最值得记住的一句话：离线 reference 准确率只是保留轨迹的代理指标；在线保留策略必须按 closed-loop rollout 评估，并把删除视为 slate 条件决策。

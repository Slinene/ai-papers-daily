---
title: 'From Sessions to Tokens: Pathwise Credit Assignment for Long-Term User Engagement
  in Generative Recommendation'
title_zh: 从会话到 Token：生成式推荐中长期参与的路径信用分配
authors:
- Kaifeng Guo
- Yu Rong
- Yukang Liang
- Jingtong Gao
- Wenlin Zhang
- Xialong Liu
- Peng Jiang
- Qingpeng Cai
- Xiangyu Zhao
affiliations:
- City University of Hong Kong
- Kuaishou Technology
arxiv_id: '2612.35210'
url: https://arxiv.org/abs/2612.35210
pdf_url: https://arxiv.org/pdf/2612.35210
published: '2026-12-21'
collected: '2026-12-23'
category: GenRec
direction: 生成式推荐 · SID token 级信用分配
tags:
- Generative Recommendation
- Semantic ID
- Credit Assignment
- Policy Optimization
- Long-term Engagement
one_liner: 将 session 级长期回报细粒度分配到 SID 的每个 token，同时保持页面整体优势
practical_value: '- 在生成式推荐或 LLM 生成 item 的场景中，若 reward 是 page/session 级，不要对同一 page
  的所有 token 使用相同 advantage；可训练 page critic，通过逐步 unmask item 的 SID token 计算增量价值，得到
  token 级 advantage，再嵌入 PPO/GRPO 更新。

  - 用 critic ensemble 加 disagreement penalty（mean - β·std）做保守价值估计，可缓解 offline/仿真训练中罕见
  page 的过优化问题；同时 critic 需要同时拟合完整 page 和 partial SID state 的回归目标，才能支撑细粒度 credit。

  - 对同一 context 生成多个候选 page，用 group-relative normalization 得到 page advantage，可消除不同
  context 的绝对分数尺度差异，比直接使用绝对 critic score 更稳定。

  - 线上部署时无需 critic 或额外 credit 计算，只需替换训练后的生成式 retrieval policy，保持下游 ranking/blending
  不变，工程侵入性低；该方法已在快手广告 retrieval 场景全量部署，对 Advertiser Value 有明显提升。'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
生成式推荐将物品表示为 Semantic ID（SID），逐 token 解码生成页面，但用户反馈是 session 级长期回报。同一页面的多个物品共同影响后续互动，将相同 credit 分配给所有 token 会强化差决策、惩罚好决策。现有方法要么只做 item/page 级优化，要么将序列级 reward 均匀分配给所有 token，缺少 session→token 的细粒度信用分配。

**方法关键点**
- 提出 S2T-PO 后训练框架：冻结 rollout policy，为同一 context 生成 W 个候选 page，用 bootstrap critic ensemble 估计页面长期价值；ensemble 采用 mean − β·std 的保守评分，惩罚不确定的页面。
- 对候选 page 做 group-relative normalization 得到 page advantage A_w，决定页面整体被强化还是抑制。
- 对每个物品的 SID 路径做 mask-to-complete 增量评估：固定其他物品，逐步揭示 SID token，critic 评估 partial page 价值，相邻差值作为 token credit，端点差作为 item credit。
- 将 token credits 中心化缩放为 zero-sum 残差，再叠加 A_w/(NL) 的均分项，得到 token advantage，保证 sum(token advantage) = page advantage；可实现同一 page 内部分 token 被强化、其他被惩罚。
- 使用 PPO-style clipped loss + KL 正则更新策略，EMA 更新 rollout policy；线上部署无需 critic 调用。

**关键实验与结果**
在 KuaiSim（KuaiRand-Pure/1K/27K）和 Agent4Rec（MovieLens-1M/Beauty）五个基准上对比 13 个 baseline。相对最强 baseline，S2T-PO 在 KuaiSim 上 Total Reward 提升 2.38%–3.94%，在 Agent4Rec 上 Exit Page 提升 1.69%–3.46%。消融显示 token 级 credit 贡献显著：仅在 KuaiRand-Pure 上，去除 token attribution 使 Total Reward 从 5.26 降至 5.11。Critic ensemble 和不确定性惩罚也均有效。线上七天 A/B 测试中，快手 mini-games 的 Advertiser Value 提升 2.56%，novel reader 提升 9.36%，曝光和成本上升均低于 1%，已全量部署，日请求超 3 亿。

**最值得记住的一句话**
页面 advantage 决定总信用，路径 credit 决定 token 间差异，二者结合才可实现 session 反馈到 token 级细粒度强化且不破坏页面整体偏好。

---
title: 'DG-HCA: Dual-Granularity Hierarchical Credit Assignment for Generative Recommendation'
title_zh: DG-HCA：生成式推荐的双粒度层级信用分配
authors:
- Yuqi Lu
- Jiayuan Ma
- Jiajun Sun
- Chenrui Wang
- Jianrui Shi
- Jing Li
affiliations:
- Harbin Institute of Technology, Shenzhen, China
arxiv_id: '2612.34367'
url: https://arxiv.org/abs/2612.34367
pdf_url: https://arxiv.org/pdf/2612.34367
published: '2026-12-21'
collected: '2026-12-22'
category: GenRec
direction: 生成式推荐 · Semantic ID 层级信用分配
tags:
- Generative Recommendation
- Semantic ID
- GRPO
- Credit Assignment
- Beam Search
- LLM4Rec
one_liner: 针对层级 SID 生成，提出轨迹级与 token 级双粒度信用分配，缓解 GRPO 序列级奖励冲突
practical_value: '- 做层级 item ID 生成式推荐时，不要用 GRPO 的 outcome advantage 广播到所有 token；按目标
  SID 路径构建局部 sibling action 组，目标 action 得正 credit，同组其它 action 均分负 credit，可避免“错的后缀被奖励、对的前缀被惩罚”的冲突。

  - 训练时用与推理一致的 constrained beam search 构造检索反馈，奖励用 rank discount 1/log2(r+1)，未命中时用最长公共前缀分数
  2^{m-D} 作为弱监督；既不改变线上推理，又能缓解 reward sparse。

  - Target-Path Recovery 可复用：当 beam 在某个深度偏离 target path，把剩余 target suffix 作为 recovery
  action 只参与 policy gradient，不写回 beam；能保护正确前缀、改善 unseen/long-tail 召回。

  - 推理成本上，显式 CoT 对长尾/稀疏交互用户更有价值；可按用户历史是否长尾做 adaptive thinking，平均延迟从 2.09s 降到 0.87s，大多数指标不降反升，适合电商召回阶段有
  reranker 的链路。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：生成式推荐通常用 RQ-VAE 得到层级 Semantic ID (SID)，再用 GRPO 做 RL。GRPO 将 outcome advantage 广播到整条 reasoning+SID 序列，无法区分层级 token 贡献。对目标 SID (+,+,+)，rollout (+,+,-) 的错误后缀可能被正 advantage 强化，(+, -,-) 的正确前缀反而被负 advantage 压制。作者在 Amazon 三个数据集抽 5k 条样本验证这种 Credit Assignment Conflict 普遍存在。

**方法关键点**：
- 用约束 Beam Search 做检索反馈：先采样 G 条 reasoning trajectory，再对每条做 valid SID 约束的 Beam Search；用检索 rank 折扣 1/log2(r+1) 和最长公共前缀分数 2^{m-D} 形成 trajectory reward，组归一化后作为 CoT credit。
- Target-Path SID Credit：沿 ground-truth SID 路径构造局部 sibling action 组；目标 action 获得正 credit，同组其它 action 均分负 credit（zero-sum），并用 beam evidence（rank 折扣 / prefix support score）调制 credit 幅度。
- Target-Path Recovery：当 beam 偏离 target path，在偏离深度把剩余 target suffix 作为 recovery action，只用于策略优化，不改变 beam 结果；多 token recovery 用长度归一化 importance ratio。
- 联合目标：CoT 分支 + SID 分支的 clipped surrogate + KL 正则。

**关键实验**：在 Amazon Industrial、Games、Office 三数据集，以 Qwen3-1.7B + LoRA 训练，与 12 个 baseline 比较。DG-HCA 在全部三数据集取得最佳 NDCG@10（Industrial 0.1026 / Games 0.0572 / Office 0.1257），优于 SAPO、SIDReasoner、OneRec-Think 等 reasoning 生成式方法。Ablation 显示去掉 SID 级 credit 明显掉点，去掉 Target-Path Recovery 也会下降；thinking 模式对 long-tail recall 更有帮助，adaptive thinking 将平均延迟从 2.09s 降至 0.87s。

**最值得记住的一句话**：RL 做生成式推荐时，credit 必须与层级 SID 的生成结构对齐，而不能只给整条序列广播 outcome advantage。

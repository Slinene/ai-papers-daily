---
title: 'STIR: State-Guided Trajectory Intervention and Repair for Agentic Reinforcement
  Learning'
title_zh: STIR：面向 Agentic 强化学习的状态引导轨迹干预与修复
authors:
- Anxin Tian
- Xing Li
- Yiming Li
- Jiannan Wu
- Ruiyuan Gao
- Lewei Yao
- Lanqing Hong
- Weizhe Lin
- Mingxuan Yuan
- Yaoyuan Wang
affiliations:
- Huawei, Hong Kong
arxiv_id: '2612.26329'
url: https://arxiv.org/abs/2612.26329
pdf_url: https://arxiv.org/pdf/2612.26329
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: Agentic RL 轨迹修复
tags:
- GRPO
- Trajectory Repair
- Agentic RL
- Teacher-Student
- SWE-bench
- State Guidance
one_liner: 提出状态引导轨迹干预修复 STIR，把失败或稀疏成功 rollout 经教师诊断修复后用于 GRPO，提升编程 Agent 独立表现
practical_value: '- 在电商/搜索 Agent 多步任务中用 GRPO/RL 训练时，若整组 rollout 全失败或只有稀疏成功，可引入结构化环境状态（搜索结果、价格、库存、用户行为）供
  teacher LLM 诊断并生成修复 action；只替换失败 slot，保留先前正确上下文，提高正样本和对比信号利用率。

  - 采用黑盒 teacher 文本接口，不依赖 logits/gradients：直接用线上 LLM API 生成修复建议，便于业务中快速接入，无需改动模型内部参数。

  - all-zero 组可加 shared-hint 组，把原本无奖励对比的失败轨迹改造成可学习样本；sparse-success 组只修失败 slot，避免过度改动正确步骤，能稳定训练。

  - 结构化 evidence + actionable guidance 消融有效，可在生产 trace 中落地：把模型决策记录与业务状态结合成诊断输入，提高可解释性和修复质量。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：训练 coding agents 的 GRPO 依赖昂贵工具调用 rollout，但 all-failure group 没有二元 reward contrast，sparse-success group 正样本稀少，训练信号弱。

**方法**：STIR 引入 state-guided trajectory intervention and repair。把结构化执行证据作为 teacher 诊断依据，经过 checked sandbox reentry，由 student 生成 correction；文本接口支持黑盒/白盒 teacher，不需要 logits/gradients。STIRs 只替换 sparse-success group 中的失败 slot；STIR 对 all-zero group 额外增加 shared-hint group，两者都保留被纠正动作的上下文。

**结果**：Qwen3-14B 上，STIR 在 SWE-bench Verified 达 20.4%，高于 base 9.8%、GRPO 17.0%，也高于 QwQ-32B 18.8% 和 Gemma3-27B 10.2%。本地验证 23.13%，比最终 GRPO checkpoint 高 4.38 个百分点；达到 GRPO 观测验证峰值的时间减少 17.5%。Offline SFT 在 verified repairs 上训练三 epochs 为 17.34%，低于 STIRs 的 21.56% 和 STIR 的 23.13%。消融说明 structured evidence 与 actionable guidance 是 recovery 的有效成分。

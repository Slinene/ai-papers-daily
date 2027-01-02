---
title: When Offline Evaluation Picks the Wrong In-Context Agent
title_zh: 离线评估何时选错上下文学习 Agent
authors:
- Bahiskara Ananda Arryanto
affiliations:
- Universitas Pembangunan Nasional “Veteran” Jawa Timur, Surabaya, Indonesia
arxiv_id: '2612.45616'
url: https://arxiv.org/abs/2612.45616
pdf_url: https://arxiv.org/pdf/2612.45616
published: '2026-12-27'
collected: '2027-01-02'
category: Eval
direction: Agent 离线评估与闭环部署偏差
tags:
- offline evaluation
- in-context learning
- closed-loop gap
- agent selection
- successive halving
- LLM agents
one_liner: 形式化固定历史离线评估与闭环部署之间的差距，并验证低成本在线检查可避免选错
practical_value: '- 电商 AI 助手、对话式推荐/搜索 agent 如果只用固定历史日志做离线选型，会掩盖其主动探索能力；上线前追加少量闭环回放或
  successive halving（约 10% 在线成本）可避免选错。

  - 将离线-在线差距拆成 missing evidence 和 misread evidence：对推荐/搜索 agent 可检查其自身轨迹与日志轨迹的分布差异，快速定位是探索不足还是读历史噪声问题。

  - 对生成式推荐、广告出价等决策 agent，日志常由旧策略采集，离线选出的新策略可能因 exploration 偏差失败；论文中 rare-goal 区域探索不足导致
  0.51 损失，应重点监控长尾/稀有场景覆盖率。

  - 模型选择不要只看离线排名置信度高，尤其对微调 LLM 或 in-context agent；工程上可用 adaptive online check 如 successive
  halving 做低成本 A/B 前筛选。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：上下文学习 Agent 通常用固定历史离线评估，但部署后必须闭环读取自己轨迹；离线排名看似可靠时也可能选错。需要理解何时固定历史评估仍能选出最优部署 Agent。

方法关键点：形式化闭环差距（closed-loop gap），将其拆分为缺失证据（missing evidence）与误读证据（misread evidence），并用 Agent 自身历史与日志历史的分布差异给出上界。

关键结果：四个环境中识别出可复现失败条件。BoxingGym 的 peregrines 环境里，固定历史离线选出的 Qwen3 32B 在 300 个新任务上误差是线上最优 Phi-4 的 1.7 倍；构造的 Dark Room 任务中，离线选出的 Decision-Pretrained Transformer 因很少探索 rare-goal 区域（仅 7% rare tasks）额外损失 0.51（0-1 尺度）；fault localization 上微调 LLM 六个种子 gap 为 0.24，但低于校正显著性阈值。对比之下，15 个开源 LLM 和 bandit pool 无失败（gap ≤0.03）。用 successive halving 在 10% 在线评估成本下回放自适应在线检查，可避免 fault-localization 失败并选到近最优 Agent。

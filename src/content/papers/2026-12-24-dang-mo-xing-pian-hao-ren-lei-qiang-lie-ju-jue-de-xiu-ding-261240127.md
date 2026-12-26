---
title: 'When Models Prefer What Humans Strongly Reject: Revision in Open-Ended Domains'
title_zh: 当模型偏好人类强烈拒绝的修订：开放式领域中的修订偏差
authors:
- Su Hyeong Lee
- Jordan Fisher
- Ben Levinstein
affiliations:
- Anthropic
- University of Chicago
- University of Illinois Urbana-Champaign
arxiv_id: '2612.40127'
url: https://arxiv.org/abs/2612.40127
pdf_url: https://arxiv.org/pdf/2612.40127
published: '2026-12-24'
collected: '2026-12-26'
category: Eval
direction: LLM 自修订与评判校准
tags:
- LLM-as-Judge
- Self-Refinement
- Human Alignment
- Calibration
- Open-Ended Generation
- Recursive Revision
one_liner: SlopBench 揭示深度递归修订让 LLM 评判偏好增强，但人类盲评几乎一致拒绝，暴露模型自评盲区
practical_value: '- 在搜索/推荐/电商文案生成中，不要把 LLM 的“修订后更好”当作质量信号：很可能只是模型口味变浓，人类反而觉得更差。需要引入盲评或人工抽检校准。

  - Agent 工作流里若采用递归自我批评+修订，应设置外部终止条件（如固定轮数、多样性阈值、人类反馈），不能仅靠 LLM judge 的“改进”信号继续迭代。

  - 对生成式推荐中的解释/理由/query 改写，可借鉴 SlopBench 的盲评设计：让人类在不知来源的情况下对初版与多轮修订版投票，量化模型偏好与人类偏好的偏差。

  - 多模型 judge 未必一致：Claude 与 GPT 家族对深度修订的偏好相差 10-30%，线上若用单一模型评判，风险被放大；建议混合多个 judge
  并监控分歧。'
score: 6
source: arxiv-cs.HC
depth: abstract
---

**动机**：语言模型越来越多同时充当“优化器”和“评判器”，在开放式概念任务（如写作、分析）中没有二元 verifier 验证修订是否真正改进，优化器与评判器可能共享盲点。

**方法**：构建 SlopBench，对 50 篇由 Opus 4.8 撰写的回答进行 16 轮递归“整篇批评-修订”，然后用 5 个 Claude 系和 3 个 GPT 系模型评判初版与深度修订版，并引入未知来源的人类盲评对照。

**关键结果**：16 轮后，Claude 系评判在 98-100% 的对比中选择深度修订端点，GPT 系为 69-86%；而人类盲评只有 8.0% 选择深度修订端点，且认为修订后的文本更差、更不有用。这一结果暴露了前沿模型在开放式任务中“越修越好”的强烈错觉，提供了一个具体的校准目标。

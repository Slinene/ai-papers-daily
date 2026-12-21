---
title: 'AI Negotiators on eBay: Market Data versus General Intelligence'
title_zh: eBay AI 谈判者：市场数据胜过通用智能
authors:
- Matt Backus
- Dirk Bergemann
- Soheil Ghili
- Jianliang He
- Xinyang Hu
- Ralvi Isufaj
- Nitzan Mekel-Bobrov
- Alex Nus
- Bruce Wen
- Zhuoran Yang
affiliations:
- UC Berkeley
- Yale University
- eBay Inc.
arxiv_id: '2612.31168'
url: https://arxiv.org/abs/2612.31168
pdf_url: https://arxiv.org/pdf/2612.31168
published: '2026-12-18'
collected: '2026-12-21'
category: Agent
direction: LLM 谈判 Agent · 市场数据微调
tags:
- LLM
- Agent
- Reinforcement Learning
- Market Data
- Fine-tuning
- eBay
one_liner: 在 eBay Best Offer 上，4B 小模型经市场数据 RL 微调，卖方可超越前沿 LLM 与人类
practical_value: '- 用真实交易/对话日志搭行为克隆仿真器，再做策略优化：不必依赖线上 A/B 试错，适合砍价、议价、智能客服等稀疏但高价值场景；LoRA
  SFT 用温度采样恢复行为分布。

  - 面对不可观测用户保留价格/偏好，可用“双向倒卖测试”评估策略利润，或通过模拟反事实 counterfactual 打点做 valuation bounds；避免仅看成交率或成交价的误导。

  - 先输出结构化意图标签（动作/价格/目的）再生成话术，类似 chain-of-thought 但标签来自真实数据，能提高可控性和解释性，可迁移到对话推荐、push
  文案生成。

  - 平台私有交易数据是护城河：小模型+领域数据可超过通用大模型；若做 Agent 入口，应优先沉淀和利用平台用户行为、价格弹性、议价记录，而非只依赖 frontier
  LLM API。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

**动机**：议价是电商高频但难评估场景：成交价不反映谈判质量，因为买卖双方保留价值不可观测。通用 LLM 可能强，但缺乏平台私有交易数据。本文在 eBay Best Offer 上用 390 万美国谈判记录研究两个问题：LLM 是否比人强；市场数据和通用智能哪个更重要。

**方法**：
- 克隆市场：Qwen3-4B 用约百万谈判做 SFT，输入公开状态（listing、profiles、历史），预测下一步动作/价格/消息标签/消息；消息标签作为结构化 CoT；LoRA 单遍训练。
- 仿真拟合：10000 held-out 双克隆模拟，成交率 41.7% vs 42.1%，折扣均值/方差、轮次、首出价与终价相关性均接近。
- 评估：用克隆插值 20 个反报价 bounds reservation prices；另用 round-trip（AI 从人类买、再卖给人类）无需保留价格直接评利润。
- 对比：5 个 frontier LLM、5 个规则策略、Qwen3-4B 未训练/蒸馏/RL 版本。

**关键结果**：
- frontier LLM 均盈利 0.4–4.3% list price，规则策略亏损；卖方/买方能力几乎零相关。
- 4B RL 模型卖方收益比起点高 9%，比人类卖家克隆高 31%；round-trip 赚 9% list price；未训练同模型亏 9%。
- 它成交率不变但价格更好，开局坚定后期让步，与人类首次还价让步不同；在 $20-100 便宜商品提升最大。

**最值得记住**：对一个谈判者，市场数据的价值超过模型尺寸。

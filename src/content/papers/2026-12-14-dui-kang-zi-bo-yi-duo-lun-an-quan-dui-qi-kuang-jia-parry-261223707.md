---
title: 'Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety'
title_zh: 对抗自博弈多轮安全对齐框架 PARRY
authors:
- Mickel Liu
- Arman Zharmagambetov
- Liwei Jiang
- Jacqueline He
- Luke Zettlemoyer
- Natasha Jaques
affiliations:
- FAIR at Meta
- University of Washington
arxiv_id: '2612.23707'
url: https://arxiv.org/abs/2612.23707
pdf_url: https://arxiv.org/pdf/2612.23707
published: '2026-12-14'
collected: '2026-12-19'
category: Training
direction: 多轮对抗自博弈安全强化训练
tags:
- Adversarial Self-Play
- Multi-Turn Safety
- RL
- LoRA
- Multi-Agent
- Reward-to-go
one_liner: 首个多轮在线自博弈安全训练框架，用共享低秩适配器的攻击者与防御者共训，大幅降低自适应多轮攻击成功率
practical_value: '- 在对话式推荐/Agent 多轮交互中，用在线自博弈生成训练样本，可应对用户行为分布漂移和对抗性诱导；可构建基于当前模型权重的
  LoRA 攻击者，生成诱导性查询，训练模型保持合规并避免不当推荐。

  - 借鉴“共享权重但梯度隔离”的架构：攻击者和防御者共享底座，但攻击者使用低秩 adapter，且攻击者梯度不回流防御者，防止多智能体训练中角色互相干扰，适合需要对抗但又要共用知识库的电商
  Agent 场景。

  - 采用 turn-level guard reward + discounted reward-to-go 做多轮对话的信用分配，把用户最终转化、投诉等长期信号回溯到早期对话轮次，解决延迟奖励问题；在推荐对话系统中，可对每一轮的用户采纳/点击/转化赋予折扣回报，有效训练多轮策略。

  - 使用轨迹级 LLM judge 惩罚“过度拒绝/过度保守”，在电商推荐中可迁移为惩罚模型过度过滤或过于保守地不展示可推荐商品，平衡安全与转化率；例如对高风险但用户明确需要的商品不过度屏蔽。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：现有静态多轮安全数据集在防御方更新后容易过时，导致训练样本 off-policy；在线自博弈能消除该分布偏移，但现有自博弈方法局限于单轮交互，且常共享攻击者与防御者权重，造成攻击者更新直接干扰防御者。

**方法关键点**：PARRY 框架让攻击者和防御者从同一语言模型派生，通过多智能体 RL 进行多轮博弈。默认变体 PARRY-Shared 中，攻击者是防御者当前权重上的低秩 adapter（LoRA），既能协同进化，又保证攻击者梯度不会修改防御者权重。奖励设计上，使用 turn-level guard reward 并以 discounted reward-to-go 回溯到早期轮次，惩罚导致后续越狱的早期让步；轨迹级 LLM judge 评估整场博弈，惩罚过度拒绝。

**关键结果数字**：在 X-Teaming 自适应多轮攻击测试（对话长度超过训练游戏两倍）中，PARRY-Shared 在 Qwen3-8B、Qwen3.5-9B、Qwen3.8-27B 上分别将攻击成功率降低 31–47 个百分点，同时保持通用能力和良性回答率，显著超越单轮对抗 RL 和多轮 SFT 基线。

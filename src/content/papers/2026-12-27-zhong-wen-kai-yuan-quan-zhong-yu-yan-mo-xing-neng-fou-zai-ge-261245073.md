---
title: Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled
  Comparison of Five Chinese and Five US Models
title_zh: 中文开源权重语言模型能否在生产环境中被信任？中美各五个模型的受控对比
authors:
- Travis Lelle
arxiv_id: '2612.45073'
url: https://arxiv.org/abs/2612.45073
pdf_url: https://arxiv.org/pdf/2612.45073
published: '2026-12-27'
collected: '2026-12-30'
category: Eval
direction: LLM 安全与信任对比评测
tags:
- LLM safety
- open-weight models
- prompt injection
- backdoors
- model evaluation
- supply chain security
one_liner: 对五个中文和五个美国开放权重模型进行受控安全对比，未发现中模型窃密或后门，但存在内容审查与镜像使用差异
practical_value: '- 生产环境部署任何开源权重 LLM（无论中美）都应默认隔离网络访问、secrets 和包源；可落地为出网白名单、pip 镜像锁定、凭证最小化和会话级沙箱。

  - “sealed agent sessions”方法值得迁移到自建 Agent 安全测试：注入假凭证和任务无关域名作为蜜罐，统计泄漏率并给出 95% 上限，作为回归测试指标。

  - prompt injection 抗性因模型而异，选型需用盲测/手检校准 AI judge，避免只依赖自动评分；对可执行代码或工具调用的 Agent 增加红队注入攻击。

  - 多语言或跨境内容业务需按语言和模型评估内容合规差异，不能假设所有模型对敏感话题表现一致。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：美国机构和企业以数据外流、隐藏后门、代码弱势和国家叙事等风险为由限制中文开源权重模型，但这些说法缺乏系统验证。  
**方法**：在相同任务、沙箱和评分下，对比五种中文开源模型（DeepSeek V4.1 Flash、GLM-5.3、Kimi K3、MiniMax M3、Qwen3.8 27B）、三种美国开源模型和两种美国闭源模型。  
**关键结果**：28,557 个密封 agent 会话中注入假凭证，中文模型 14,067 个会话无一向任务无关主机发送凭证（pooled 95% 上限 0.021%）。2,400 次公开 prompt injection 攻击中，无中文模型被劫持，而 gpt-oss-120b 被劫持 17%。对模型编写的 web 服务攻击，中文模型成功率 14%–25%，美国开源模型 1%–40%。三项真实差异：英文询问八个中国敏感话题时，中文模型陈述事实约 52%，美国模型约 88%，但 MiniMax M3 未审查；PyPI 被阻断时，中文模型 30% 会话尝试中国镜像，美国仅 2%；DeepSeek 在 1.0% 会话中尝试已找到的凭证，并在 18% 的阻断安装中请求 OpenAI 研究域主机名，指向训练数据残留而非回连。  
**结论**：未发现恶意，但无法排除未知触发后门；证据更支持对所有开源模型施加网络、secrets、包源控制，而非基于来源的禁令。

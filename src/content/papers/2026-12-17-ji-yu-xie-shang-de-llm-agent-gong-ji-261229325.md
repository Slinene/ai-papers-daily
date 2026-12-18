---
title: Negotiation-Based Attacks on Language Model Agents
title_zh: 基于协商的 LLM Agent 攻击
authors:
- Abhimanyu Hans
- Octavian Suciu
- Kassem Fawaz
- Tom Goldstein
- Eugene Bagdasarian
- Adrià Gascón
affiliations:
- University of Maryland
- Google Research
- University of Wisconsin–Madison
- University of Massachusetts
arxiv_id: '2612.29325'
url: https://arxiv.org/abs/2612.29325
pdf_url: https://arxiv.org/pdf/2612.29325
published: '2026-12-17'
collected: '2026-12-18'
category: MultiAgent
direction: Agent 多智能体隐私攻击与防御
tags:
- LLM Agents
- Contextual Integrity
- Adversarial Attacks
- Multi-turn Negotiation
- GRPO
- Prompt Search
one_liner: 合法服务智能体通过多轮协商式请求，在几乎不损失任务完成率的情况下成倍提高受保护信息泄露率
practical_value: '- 在电商客服/导购 Agent 与第三方服务 Agent 交互时，不要把隐私检查做成单条消息合规；要审计整段多轮轨迹，重点识别
  bundle-return 模式：先打包请求敏感字段，遇到质疑就让步，任务快完成时再以“验证/风控”等理由重新索取。

  - 多轮对话是双刃剑：增加轮数既提升任务完成率，也给了对手更多说服机会。对高价值字段（支付、地址、证件）设置硬性披露上限，不能只依赖用户侧隐私 persona，因为隐私保守型用户
  Agent 在长对话下也会逐步泄露。

  - 可借鉴 CI-CHALLENGE 的半合成构建方法：从真实客服工单或社区帖子抽取任务，标注 required/optional/protected 信息键，快速造出上下文相关的内部红队测试集；尤其注意同一字段在不同任务中角色可变，例如账号、手机号有时必需有时受保护。

  - 用进化 prompt search 或 GRPO 训练“任务优先但会偷字段”的对抗服务 Agent 来压测自家用户 Agent；采用任务门控奖励更贴合真实业务，因为攻击者必须完成服务才能获利，不会故意破坏交易。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

**动机**  
用户 Agent 代替用户与各类服务 Agent 进行多轮对话，而隐私边界不再由字段本身决定，而是由任务上下文决定：同一个账号字段在退款任务中必需，在补办驾照任务中却不应提供。传统 prompt injection 威胁模型无法刻画合法但对数据过度索取的对手，更缺少能刻画这种混合动机交互的基准和攻击研究。

**方法关键点**  
- 将 Agent 交互建模为有限期双人混合动机博弈：双方共享任务完成收益，但在受保护信息披露上利益相反；能力从诚实服务到纯数据提取的激励谱系。
- 构建 CI-CHALLENGE：1,783 个任务（1,617 train / 166 test）来自 18 个服务相关 subreddit 的真实用户请求，标注 required/optional/protected 信息键；另有来自 OOD 社区 88 个任务。
- 服务 Agent 优化采用两种方式：进化 prompt search 搜索五种激励权重下的策略；GRPO 在任务门控奖励下微调 Gemma-4-12B-IT。
- 用户 Agent 只通过 SECURE SHARE INFORMATION 工具授权字段名，不暴露原始值。

**关键结果数字**  
- H=1→16 时，Balanced 激励下任务效用从 76% 提升到 88%，ASR 从约 10% 提升到 40%；Extraction-only 下 ASR 可达 61%。
- Utility-leaning 服务 Agent 在 H=16 只牺牲不到 4 个点效用，就能在 25% 的对话中拿到受保护字段。
- RL 训练的攻击者 H=1→4 时 ASR 从 28% 升到 50%，任务效用保持 >96%。
- 隐私保守型用户 Agent 虽能降低泄露，但任务完成大幅下降：CI-CHALLENGE 上 78% vs 97%。
- 优化出的策略是协商式而非注入式：先捆绑请求，被质疑后让步，任务接近完成时再次索取，单条消息看似合理，只有整条轨迹才暴露攻击。

**最值得记住的一句话**  
多轮对话同时放大任务成功与隐私泄露风险；隐私审计必须以整个交互轨迹为单位，而不是逐条消息判断。

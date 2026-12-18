---
title: 'Apriel Agent Preview: Efficient Post-Training for Enterprise Agents'
title_zh: 面向企业 Agent 的高效后训练：Apriel Agent Preview
authors:
- Shruthan Radhakrishna
- Esakkivel Esakkiraja
- Masoud Hashemi
- Khalil Slimi
- Akintunde Oladipo
- Pulkit Pattnaik
- Kelechi Ogueji
- Jagath Sai Narayana Kakaraparty
- Shashank Maiya
- Saloni Mittal
affiliations:
- ServiceNow CoreAI
arxiv_id: '2612.25636'
url: https://arxiv.org/abs/2612.25636
pdf_url: https://arxiv.org/pdf/2612.25636
published: '2026-12-14'
collected: '2026-12-18'
category: Agent
direction: 企业 Agent 高效后训练与能力合并
tags:
- post-training
- synthetic data
- RL distillation
- model merging
- agentic decontamination
- enterprise agents
one_liner: 用难度校准合成数据、RL 蒸馏与模型合并，在约 12,500 GPU 小时内把紧凑模型改造成企业级 Agent
practical_value: '- 数据侧：把「当前模型失败、强模型成功」作为筛选条件，生成电商/推荐 Agent 的可验证任务；例如商品搜索→详情→加购→下单的多应用流程，只保留能验证最终状态且难度落在模型学习区的样本，避免浪费合成数据预算。

  - 去污侧：环境型 Agent 数据不能只做文本去重，要复现 rollout 的写操作/工具调用，并与评测 grader 的状态检查对齐；做推荐/广告多跳操作数据时建议加入动作重叠筛查，防止模型背路径。

  - 训练侧：SFT 混合基座模型自生成跨域回复，以极低成本对抗灾难性遗忘；适合在已有推荐/会话模型上做领域增量训练时稳定通用能力。

  - 架构侧：领域老师 RL 生成成功轨迹后蒸馏进 SFT，比在线 RL 更易复用；单应用/跨应用专家分训后用 task arithmetic 合并，最后用 MoE
  专家选择调行为，适合电商多条业务线先独立训练再合并的路线。'
score: 8
source: huggingface-daily
depth: full_pdf
---

动机：企业级 Agent 需要在敏感数据上反复调用模型，外部 API 有成本、延迟与数据出域风险；紧凑开源权重模型更适合内部部署。但 26B 级别紧凑模型通用能力明显落后于前沿大模型，企业场景还要求跨应用工作流、政策合规、证据支撑、表格分析与多语言/图像理解等复合能力。该工作用约 12,500 GPU 小时预算对 Gemma-4-26B-A4B-it 做后训练，目标是把企业能力注入紧凑模型而不牺牲基础能力。

方法关键点：
- 数据生成：AutoSynthData 以可执行环境 + 验证器生成任务，先诊断当前模型与强教师之间的差距，提炼成 sanitized capability card 再生成变体；候选要经过正验证（参考轨迹可解）、负验证（错误结果被拒）、critique-repair 与覆盖审查。
- 难度校准：保留当前模型多数失败、强模型多数成功的任务，集中在可学习信号区间；对话指令任务按 5 次尝试中 1-2 次成功且含指令失败的标准筛选/编辑。
- 动作级去污：除文本 n-gram / embedding 相似度外，检查训练 rollout 与基准任务在状态变更和写操作上是否重叠，避免背工具调用路径。
- 分阶段 SFT 与回放：先 broad joint SFT，再 incremental 引入更难任务；把基座模型自生成回复混入训练，保留基础能力。
- RL 蒸馏与合并：训练知识支撑与客服两个 GRPO teacher，将成功轨迹蒸馏进 joint SFT；两个 workflow 专家用 task arithmetic 合并；最后用模型引导的 MoE 专家选择，每层保留 32 个 generalist 专家 + 96 个 workflow 专家，恢复推理行为。

关键结果：在 8 个企业 Agent 基准上，Apriel 将 Gemma 的 τ3-Banking 从 15.12 提升到 40.55，τ3-Telecom 从 66.67 到 96.49，AutomationBench 从 13.50 到 38.83，EnterpriseOps Gym v1.1 从 33.99 到 58.63，DSBench 从 56.29 到 76.25，StarShell 从 33.33 到 79.49，SkillsBench 从 31.4 到 56.7，内部 Support QA 从 58.44 到 80.9。Apriel 超过 Inkling 2 Mini 和 Nemotron 3.5 Super VL，并在 AutomationBench 与 Beam 501B 持平、τ3-Banking 超过 Beam。控制基准显示基础能力基本保留。

最值得记住的一句话：可验证的难度校准合成数据 + RL 教师蒸馏 + 分阶段 SFT + 权重合并，是在小预算下把紧凑模型改造成企业级 Agent 的可复现路线。

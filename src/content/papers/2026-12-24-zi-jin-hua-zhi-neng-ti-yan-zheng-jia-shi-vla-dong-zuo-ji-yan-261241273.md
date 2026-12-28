---
title: Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections
title_zh: 自进化智能体验证驾驶VLA：动作级先验修正
authors:
- Jiho Choi
- Vijay Kumar BG
- Sparsh Garg
- Hyunjung Shim
- Manmohan Chandraker
- Abhishek Aich
affiliations:
- KAIST
- NEC Labs America
- UC San Diego
arxiv_id: '2612.41273'
url: https://arxiv.org/abs/2612.41273
pdf_url: https://arxiv.org/pdf/2612.41273
published: '2026-12-24'
collected: '2026-12-28'
category: Eval
direction: Agent 自适应验证 · 先验修正
tags:
- Agentic Verification
- LLM Priors
- Driving VLA
- Prior Correction
- Closed-loop Simulation
- Active Experiment Selection
one_liner: TestDrive通过自进化智能体学习动作级先验修正，在预算受限的闭环仿真中高效验证驾驶VLA
practical_value: '- 在推荐/广告效果预估中，LLM 先验常对某些场景产生系统性偏差（如新商品、低曝光人群），可借鉴 TestDrive 学习“动作级/场景级修正系数”而非直接使用全局先验：保留每个场景自身先验，仅施加可学的修正，小样本下更稳健。

  - 预算受限的离线评估或 A/B 实验流量分配可参考其“会话内自适应选择信息量大的实验”策略：优先测不确定性高且能区分答案的配置，避免均匀分配流量导致样本浪费。

  - 跨会话记忆与修正复用具有工程价值：将历史实验中不同流量类型、时间窗、坑位的 LLM 预估偏差存成可插拔经验，应用到未见场景的初始预估，类似 meta-learning
  的先验校准。

  - 若业务中以 QA 形式回答“策略在 X 条件下的失败率/转化率”，可把连续指标离散化（rare/sometimes/often）让 LLM 先验参与，但必须搭配实测校正，避免直接相信
  LLM 先验。'
score: 6
source: arxiv-cs.CV
depth: abstract
---

动机：驾驶 VLA 策略在多样化交通条件下的评估依赖昂贵的闭环仿真，预算受限。LLM 生成的先验常与真实失败率存在显著偏差，且类似机动动作的偏差模式可能反复出现。

方法：TestDrive 自进化验证智能体。会话内，智能体自适应选择信息量大的仿真实验，将观测结果与 LLM 先验估计融合，回答行为问题（如某条件下驾驶出错频率）。跨会话，利用观测结果学习动作级先验修正：不对失败率直接转移，而是对每个条件自身的先验施加修正。学到的修正会复用，改善未见条件的初始估计。

结果：构建两个验证 QA 基准 B2D-VerQA-192 和 CVC-VerQA-50，覆盖驾驶失败与交通规则相关结果，参考答案来自独立闭环仿真。在单会话 144 次仿真请求下，TestDrive 在两个基准、两个驾驶 VLA 政策（SimLingo 和 ORION）上比最强基线高 2.6 至 6.2 个百分点。持续验证中，学习到的修正使新条件初始准确率相对无修正记忆变体提升 9.2 个百分点（SimLingo）和 16.8 个百分点（ORION）。

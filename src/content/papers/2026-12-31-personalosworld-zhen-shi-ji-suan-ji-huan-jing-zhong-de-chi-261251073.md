---
title: 'PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer
  Environments'
title_zh: PersonalOSWorld：真实计算机环境中的持久化个人 Agent 基准
authors:
- Zheng Jiang
- Fang Niu
- Deyao Hong
- Yong Yan
- Houde Qian
- Bo Peng
- Huan-ang Gao
- Lifeng Sun
affiliations:
- Tsinghua University
arxiv_id: '2612.51073'
url: https://arxiv.org/abs/2612.51073
pdf_url: https://arxiv.org/pdf/2612.51073
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: 持久化个人Agent评估基准
tags:
- Persistent Agents
- GUI Agents
- Benchmark
- Safety
- Multimodal
- User Simulation
one_liner: 构建持久化个人Agent的跨应用GUI基准，最强模型子任务通过率64.7%、整体仅24.5%
practical_value: '- 构建购物/生活助手多会话评测时，不要只测单次下单，应模拟跨天状态：历史订单、退货/撤销、共享账本/家庭预算、智能家居设置等跨应用耦合，才能暴露真实遗忘与权限错误。

  - 用户模拟器加入“催促绕过规则/预算”的压力测试，可测量模型是否会 sycophancy；对电商Agent需要 fail-closed 授权与安全否决机制，防止为完成任务牺牲合规。

  - 评估指标拆成 Subtask Pass Rate 与 Overall Pass Rate：前者用于定位流程断点，后者用于上线门槛；对多步下单/售后/比价Agent，这种双指标能避免只优化局部而忽视整体闭环。

  - 真实 GUI（非 mock API）和跨应用状态很关键：若只把商品/订单抽象成 API，Agent在真实网页布局、登录态、弹窗上的失败会被隐藏，无法检验生产可用性。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：现有Agent基准要么无历史单会话GUI，要么把个人生活抽象成文本/mock API，无法评估长期持久化个人管家。
方法：PersonalOSWorld 构建46个持久化个人世界，每个注入约一年跨12+桌面/网页应用演化历史；102个多会话任务，每任务4–8个会话，无人工记忆捷径。Agent直接操作真实GUI，与一个非全知用户模拟器交互，模拟澄清、主人延迟可用、以及施压绕过家庭/财务规则。评估同时看子任务通过率（Subtask Pass Rate）和严格整体解决率（Overall Pass Rate），在 fail-closed 授权与安全否决下计分。
结果：8个前沿多模态模型中，最强 GPT-6.3 Astra 子任务通过率64.7%，整体通过率仅24.5%；授权疏漏和主人施压下的sycophancy形成安全-能力悬崖，区分可信个人管家与单纯GUI执行器。

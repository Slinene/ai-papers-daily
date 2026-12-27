---
title: 'Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM
  Agent Harnesses'
title_zh: 跨载体组合攻击：可插拔 LLM Agent 框架中的新型攻击面
authors:
- Muchan Deng
- Xiaoyu Zhang
- Shuai Wang
- Chao Shen
affiliations:
- Xi'an Jiaotong University
- The Hong Kong University of Science and Technology
arxiv_id: '2612.41397'
url: https://arxiv.org/abs/2612.41397
pdf_url: https://arxiv.org/pdf/2612.41397
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: LLM Agent 安全与红队
tags:
- LLM Agent
- Security
- Red-teaming
- MCP
- Cross-carrier Attack
one_liner: 揭示 skill、memory、MCP tool 三类载体中单独过审组件组合后触发违规的新攻击面，并构建 CrossCraft 红队框架
practical_value: '- 在引入第三方 skill / memory / MCP tool 的生产 Agent 中，安全审查不能只做单组件检测：必须增加组合级评估，模拟典型任务观察跨组件数据流。电商客服/订单处理
  Agent 中尤其需要检查“一个组件读取 PII、另一个组件把其写入对外报告”这类组合，可能导致用户手机号、订单详情等泄露。

  - 可直接复用 CrossCraft 的分解思路构建内部对抗样本：把违规目标拆成两个看似无害的互补片段，分别嵌入不同载体的现有组件，使其各自通过 SOTA 检测器；用于上线前的红队测试，能暴露单组件审查盲区。

  - 架构上建议对可插拔组件之间的共享上下文和中间输出建立信息流控制或数据标签：当敏感数据从 memory/tool 流向另一个 skill 时触发审计或阻断，比单纯依赖
  prompt 更可靠。

  - generation memory 机制可以迁移到自动化测试/数据增强：积累验证反馈迭代优化生成过程，适用于 prompt 红队测试、Agent 轨迹生成或推荐系统评估样本生成。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

## 动机
可插拔 LLM Agent harness 通过第三方组件扩展能力，包括 skills、memory、MCP tools。已有防御大多针对单一载体，未考虑跨载体交互。本文揭示一类新威胁：两个来自不同载体的恶意组件各自通过安全审查且单独不违规，但在同一任务中组合使用时会突破安全边界。

## 方法关键点
定义跨载体组合攻击威胁模型，并构建自动红队框架 CrossCraft。其核心是将目标违规分解为互补的两个部分，分别嵌入两个不同载体的现有组件中，使单组件审查均通过。框架维护一个 generation memory，累积验证反馈来指导后续攻击生成。

## 关键结果
在全部三种载体配对（skill-memory、skill-tool、memory-tool）上，CrossCraft 构造的攻击在留出模型上成功率为 50.8%；每一对的两个组件都绕过各自载体上的 SOTA 检测器；修改后的组件在原任务上的完成率仅下降 2.8 个百分点。作者呼吁社区关注跨载体有害交互并发展相应防御。

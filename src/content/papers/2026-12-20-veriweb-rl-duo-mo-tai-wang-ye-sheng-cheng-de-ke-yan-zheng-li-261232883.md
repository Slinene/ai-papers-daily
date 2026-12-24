---
title: 'VeriWeb-RL: Agentic Reinforcement Learning for Multimodal Web Generation with
  Verifiable Rewards'
title_zh: VeriWeb-RL：多模态网页生成的可验证奖励强化学习框架
authors:
- Xingjian Tao
- Yifan Song
- Yiwei Wang
- Yujun Cai
- Xinghua Qu
- Jing Tang
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
- Nanyang Technological University, Singapore
- Southeast University
- Independent Researcher
- The Hong Kong University of Science and Technology
arxiv_id: '2612.32883'
url: https://arxiv.org/abs/2612.32883
pdf_url: https://arxiv.org/pdf/2612.32883
published: '2026-12-20'
collected: '2026-12-24'
category: Other
direction: 多模态网页生成 · 可验证奖励 RL
tags:
- Multimodal Web Generation
- Verifiable Rewards
- GRPO
- Agent
- HTML Generation
- Reinforcement Learning
one_liner: 用浏览器几何与截图结构构建可验证奖励，无 VLM 裁判，GRPO 联合优化规划与 HTML 生成
practical_value: '- 对需要 LLM Agent 生成网页/落地页/广告素材的业务，可用浏览器几何（元素位置、尺寸）+截图视觉结构构造确定性 reward，替代
  VLM 评分，降低在线优化成本和噪声，提高可复现性。

  - 几何 reward 约束布局与元素定位，截图结构 reward 捕获视觉质量，二者互补；做生成式 UI/商品详情页/个性化 banner 时可借鉴这种多信号组合，避免单一规则或
  VLM 的缺陷。

  - 共享 final-page reward 通过 GRPO 联合优化 planning 与 HTML 生成，说明端到端页面级奖励能协同改进规划与生成，适合训练
  agent 生成营销页面或活动物料。

  - 业务落地需先标准化渲染环境和评分配置，保证 reward 确定性；这提示在内部搭建可验证评估管线比依赖外部 VLM 更稳定。'
score: 7
source: arxiv-cs.MM
depth: abstract
---

**动机**：多模态网页生成需要同时协调结构、视觉设计与媒体元素，本质是 agentic 任务；虽然强化学习能提升 agent，但奖励信号质量至关重要。现有 VLM 裁判成本高、噪声大、难以复现，手工规则又对视觉质量反馈有限。

**方法关键点**：VeriWeb-RL 将浏览器渲染后的几何信息（元素位置、尺寸等）与截图级视觉结构结合，生成确定性的组合 reward，对固定渲染页面和评分配置可复现，无需 VLM 裁判。采用共享 final-page reward，通过 GRPO 同时优化规划和 HTML 生成。

**结果**：在 MM-WebGen-Bench 上，基于 Qwen3.5-9B 的模型在全部六个评估维度上均超过基座；reward 消融显示几何与截图反馈互补；在 WebGen-Bench 上通用网页生成能力无明显下降。

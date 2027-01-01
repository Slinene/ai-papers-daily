---
title: 'SkyCUA: Towards Real-Time Computer-Use Agents'
title_zh: SkyCUA：面向实时 Computer-Use Agent 的双速框架
authors:
- Yuhan Guo
- Pengfei Wang
- Qiankun Shi
- Feng Ji
- Wang Qi
- Yidong He
- Sicong Xie
- Guannan Zhang
- Xin Jin
- Wenjun Zeng
affiliations:
- Shanghai Jiao Tong University
- Accio Team, Alibaba Group
- Eastern Institute of Technology, Ningbo
- Institute of Automation, Chinese Academy of Sciences
arxiv_id: '2612.48821'
url: https://arxiv.org/abs/2612.48821
pdf_url: https://arxiv.org/pdf/2612.48821
published: '2026-12-29'
collected: '2027-01-01'
category: Agent
direction: 双速 Computer-Use Agent 实时决策
tags:
- Computer-Use Agent
- GUI Grounding
- Latency
- Distillation
- Fast-Slow
- LoRA
one_liner: 双速框架 SkyCUA 让 GUI Agent 一次前向预测点击并保留按需推理
practical_value: '- 双速架构适合低延迟在线决策：把常规动作交给 fast policy 单次前向预测，复杂/停滞 step 路由到 slow policy
  并接受其 short plan。电商后台自动化、广告投放 RPA、智能客服导购等场景可用相同模式降低 GUI Agent 延迟。

  - 用 pre-action hidden state 蒸馏替代 rationale 蒸馏：slow teacher 在生成 command 前的固定大小 hidden
  state 作为 fast action slot 目标，fast 不生成 CoT 也能继承推理能力。适合把大模型推理能力压缩到线上小模型，尤其推理文本长度不可控的推荐/搜索
  Agent。

  - 结构化 action head 而非自回归坐标生成：operation head + patch selection + signed attention
  fusion + 8×8 offset head，可以显著提速。若业务中有需要点击/定位的 RPA 或价格监控 agent，可借鉴逐 patch 定位 + 局部精修。

  - 不确定性触发式 slow 介入：用归一化熵、top-2 概率差、spatial entropy 判停，能避免每个 case 都调用大模型，适合推荐/广告系统中“常规模型打底、复杂
  case 升级处理”的工程架构。'
score: 8
source: huggingface-daily
depth: full_pdf
---

## 动机
Computer-use agent 通常要先逐 token 生成 reasoning trace 再点击，延迟过高，在实时游戏或动态界面中容易错过目标。但直接关闭显式推理会显著掉分：同一 27B backbone 在 WebArena-282 上从 54.26% 降到 40.78%。因此需要在单次前向动作速度与多步决策质量之间找平衡。

## 方法关键点
- 在同一个冻结 VLM 上加 LoRA、learned thinking slots 和结构化 heads；用 8 个 thinking slots + 1 个 action slot 一次前向预测操作类型和网格坐标。
- 点击定位不做自回归：patch selection + signed attention fusion 复用 backbone attention maps，再在 8×8 grid 内用 offset head 精修。
- Stage 3 预动作状态蒸馏：slow teacher 读 rationale 后、生成 command 前的 hidden state 作为 fast action slot 蒸馏目标；fast 不生成 rationale。
- Stage 4 快慢协作：不确定性或停滞触发 slow policy 单步介入，输出替换 action 和 short plan，后续 fast steps 按 plan 执行。

## 关键实验
- 实时：SkyCUA-9B 在 Aim Trainer 平均 208.3 ms/target，native reasoning 为 2091 ms；Click Grid 达 558 clicks/min，而 native direct 为 309、reasoning 仅 26。
- 多步：WebArena-282 27B 由 54.26% 提升到 62.77%，模型耗时从 134.0s 降到 32.8s（4.09×）；OSWorld-50 由 57.62% 提升到 65.62%，耗时从 307.1s 降到 75.9s；ScaleWoB-162 由 77.78% 提升到 84.57%，耗时从 35.74s 降到 8.23s。
- 代价：单屏 grounding 分数略降，9B ScreenSpot-Pro 为 -10.25 pp，27B 几乎打平；WebGames-22 掉分，说明复杂游戏仍偏好显式推理。

## 最值得记住的一句话
把 slow teacher 的 pre-action hidden state 蒸馏进 fast action slot，可以在不生成 rationale 的情况下把显式推理能力压缩到单次前向动作预测中。

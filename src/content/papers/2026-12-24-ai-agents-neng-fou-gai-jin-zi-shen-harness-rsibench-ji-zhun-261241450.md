---
title: 'RSIBench: Can AI Agents Improve Their Own Harnesses?'
title_zh: AI Agents 能否改进自身 Harness？RSIBench 基准
authors:
- Yuxuan Zhang
- Haoxiang Cao
- Weicheng Gu
- Weichu Xie
- Hao Zhang
- Yiwen Xie
- Zhishang Xiang
- Junwen Miao
- Dingjie Song
- Zining Huang
affiliations:
- University of British Columbia
- Vector Institute
- University of Waterloo
- UC Berkeley
- Google
arxiv_id: '2612.41450'
url: https://arxiv.org/abs/2612.41450
pdf_url: https://arxiv.org/pdf/2612.41450
published: '2026-12-24'
collected: '2026-12-25'
category: Agent
direction: 递归自我改进 · Agent harness 基准
tags:
- RSI
- Agent Harness
- Benchmark
- Self-Improvement
- Generalization
one_liner: 构建 RSIBench 评估 agent 在固定权重下修改自身 harness 并泛化到留存任务的能力
practical_value: '- 将 agent harness（prompt 模板、工具选择策略、状态机、feedback 回路）视为可版本化配置，用离线任务轨迹回放自动调优；每次修订只在训练任务上验证通过才替换，类似
  CI/CD 的 canary 发布，避免污染线上。

  - 必须拆分训练任务与 held-out 任务来评估自动调优效果，模型驱动的修订容易过拟合调优集；在电商 query 改写、推荐文案生成等场景，应保留跨品类/跨场景的
  holdout 流量计算 RSI lift。

  - 跨域迁移差异明显，当用 agent 自我改进优化搜索/推荐链路时，应分域监控修订是否对某些品类产生负面影响，必要时按域维护 harness 版本。

  - 工程实现上可参考 RSI lift 指标：新 harness 相对初始 harness 在未参与优化任务上的增量，作为自动迭代是否上线的关键门槛，而非只看训练任务收益。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

## 动机
递归自我改进（RSI）通常要求系统改进自身并重复迭代。随着 agent harness（工具、上下文、反馈使用方式）越来越关键，修改 harness 是实现 RSI 的近期可行路径。但尚不清楚现有 agent 能否真正改进自己的 harness，改进能否泛化到未见任务。

## 方法关键点
RSIBench 提供 100 个跨 Terminal、Environment Learning、Software Engineering、Science 的任务。每一轮，agent 基于任务轨迹修订开源 Pi harness，模型权重保持不变；若修订在训练任务上提升表现则替换当前 harness。agent 随后用新 harness 继续解决任务并提出下一轮修订。最终在 held-out 任务上计算 RSI lift（最终 harness held-out 分数 − 初始 harness held-out 分数）。

## 关键结果
评估 7 个模型。Claude Opus 5 在全部 held-out 任务上 RSI lift 为 +8.33 pp；GPT-5.5 总体仅 +0.55 pp 且不均衡：在 Science 训练任务有提升，但 held-out 任务掉 8.33 pp；跨域迁移随源-目标对差异大。说明 RSI 评估必须看 held-out 泛化。

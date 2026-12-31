---
title: 'How Many Answers Should We Retry: The Limits of Re-optimization after Conformal
  Calibration'
title_zh: 重试多少次答案：Conformal 校准后再优化的限制
authors:
- Beining Xu
- Qiang Ma
- Jiahao Yuan
- Sichen Wang
- Chengxi Kuang
- Yixin Yang
- Zhiyuan Wang
- Kaidi Xu
affiliations:
- Shenzhen MSU-BIT University
- The University of Hong Kong
- East China Normal University
- City University of Hong Kong
- Hong Kong Institute of AI for Science
arxiv_id: '2612.49050'
url: https://arxiv.org/abs/2612.49050
pdf_url: https://arxiv.org/pdf/2612.49050
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM 服务重试策略与风险校准
tags:
- conformal prediction
- LLM retry
- risk control
- cost optimization
- calibration
one_liner: 提出 Select 框架，分离 conformal 校准与预算选择，在风险可控下最大化重试净效用
practical_value: '- 将「统计风险校准」与「预算/价格选择」分离：先对保守基线做联合风险控制，再在其认证范围内优化净效用，避免选中某个 cap 后风险保证失效的问题。电商/广告中多预算档位或多模型路由场景可直接复用这一思路。

  - 使用 exchangeable batches 校准联合失败事件（例如成本超支或收益不达 fallback），而不是对单点设置分别保证。这适合需要同时比较多个运营策略的场景，如
  push 文案生成、智能客服路由、广告创意评估的模型升级决策。

  - 引入 Surface 基线策略——只重试已知错误的请求，并把增益边界传播到未选择的重试长度。工程上可先部署保守策略积累校准记录，再安全扩展重试范围，逐步提升收益。

  - 实验中 Select 在联合检查所有 caps 和 prices 时失败 batch 比例与基线完全相同（5%），说明优化未增加风险。业务中做类似多臂决策优化时，应保留校准集做联合验证，而不仅看单点平均指标。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：语言模型服务中，重试更贵的模型既可能修复错误也可能破坏正确答案，因此需要决定重试列表停在哪里。运营者经常比较不同消费上限和价格，但单独为每个设置提供的风险保证在选择后可能失效；用单一惩罚校准虽能保护比较，却会抑制有利可图的重试。

方法关键点：提出 Select 框架，将 conformal calibration 与 spending 决策分离。先在 exchangeable batches 上校准基线策略 Surface，控制“任何推荐未能覆盖成本或匹配 fallback”这一联合事件的失败概率。由于购买共享结果，可将增益边界传播到基线从未选择的重试长度。Select 在认证长度集合上最大化预测净效用，同时保持 Surface 的联合失败事件不变。进一步刻画了保留更多校准记录如何改变有效决策集，并推导出额外调用增益的精确范围。

关键结果：在 9 个数据集、12,937 条 prompts 的 paired replays 中，在最大 cap 和价格 0.20 correct answers per call 下，Select 将平均净效用从 1.19 提升至 2.59，平均调用数从 4.15 增至 9.27。联合检查所有 caps 和 prices 时，两个策略提供失败选择的 batch 比例完全相同（5%），表明 Select 的优化没有增加风险。

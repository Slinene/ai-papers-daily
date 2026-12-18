---
title: 'RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in
  Batched Data Streams'
title_zh: RoVeRSI：批量数据流中噪声反馈下的滚动验证递归自我改进
authors:
- Hui Liu
- Ziwei Wu
- Ziwei Dong
- Yan Han
- Juanhui Li
- Xing Wu
- Hongye Sun
- Rui Mao
- Zhiji Liu
- Qi He
affiliations:
- Microsoft
arxiv_id: '2612.25282'
url: https://arxiv.org/abs/2612.25282
pdf_url: https://arxiv.org/pdf/2612.25282
published: '2026-12-15'
collected: '2026-12-18'
category: Agent
direction: Agent 自我改进 · 噪声反馈流
tags:
- Recursive Self-Improvement
- Noisy Feedback
- Continual Learning
- Verification
- Agent
- Data Streams
one_liner: 提出滚动验证递归自我改进工作流，从噪声反馈流中持续优化 agent，避免过拟合单条错误反馈
practical_value: '- 线上用点击、转化、会话满意度等业务反馈调 agent 或 prompt 时，不要让单条反馈直接触发变更合并；可改成：候选修改先在后续流量批次上做
  shadow 评估，积累足够证据再合并，避免把噪声错误强化进系统。

  - 借鉴“学习与验证同源”的做法：不额外引入干净标注，用时间切分数据流，新反馈负责 propose，后续 batch 负责 validate；适合持续优化 QueryRec、RAG
  查询改写、广告文案生成等噪声反馈丰富的场景。

  - 合并后的策略保持可逆并持续监控，线上指标劣化时快速回退到上一个稳定版本；这种滚动保留/修订/移除机制可作为在线 RL 或 bandit 安全约束的轻量替代。

  - 在生成式推荐或 Semantic ID 学习中，如果用用户行为反馈作为弱监督，可参考其“只在未参与生成/选择的任务上评估”的验证设计，降低 reward hacking
  风险。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：Recursive self-improvement (RSI) 能让 agent 依据反馈修改自身配置，但工业系统需要随用户需求和运行条件持续进化。高质量反馈往往依赖昂贵人工审核，而日常用户/系统交互产生的反馈虽然自然且能反映环境变化，却普遍存在噪声：不完整、不一致甚至错误。传统 RSI 方法在干净反馈和固定任务集上有效，直接用于噪声反馈会奖励那些只是复现反馈中错误、对后续任务无帮助的修改。

方法关键点：RoVeRSI 采用滚动验证工作流。它从 incoming feedback 提出候选变更，在后续未参与变更生成或选择的任务上评估其效果；跨任务累积的证据指导是否合并。合并后的变更继续验证，根据表现决定保留、修订或移除。整个过程只使用同一条噪声反馈流，不需要额外干净监督来源。

关键结果：在内部工业数据集和公共持续学习基准上，RoVeRSI 随着噪声反馈批次到达实现了增量演化，held-out 性能超过评估的 RSI baselines，同时保留了大部分干净反馈场景下的收益。

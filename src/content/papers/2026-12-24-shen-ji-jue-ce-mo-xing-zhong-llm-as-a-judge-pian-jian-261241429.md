---
title: Auditing LLM-as-a-Judge Biases in Decision Models
title_zh: 审计决策模型中 LLM-as-a-Judge 偏见
authors:
- Wanqiong Deng
- Zixiang Xu
- Yue Zhao
affiliations:
- University of Southern California
arxiv_id: '2612.41429'
url: https://arxiv.org/abs/2612.41429
pdf_url: https://arxiv.org/pdf/2612.41429
published: '2026-12-24'
collected: '2026-12-27'
category: Eval
direction: LLM-as-a-Judge 偏见审计
tags:
- LLM-as-a-Judge
- Bias Audit
- Decision Models
- Preference
- Evaluation
- System One
one_liner: 对 20 个决策模型审计七类偏见，发现训练会缩小但保留顺序与权威偏见，且模型继承骨干自偏好
practical_value: '- 在电商/广告/推荐场景用 LLM 做 judge（如商品文案质量、广告合规、推荐理由评估）时，必须审计选项顺序和权威声明偏见：财务问题上权威支持错误选项使准确率从
  79% 降至 53%，若应用于自动审核或排序会直接造成经济损失。

  - 若采用决策模型输出概率并设置阈值触发动作（如自动路由、内容过滤、强化学习奖励），需特别关注模型从 backbone 继承的自偏好（对自身生成答案的偏好），可通过盲测与无关模型输出对比来量化，避免系统偏向某一方。

  - 微调 judge 模型会缩小偏见但不会消除，顺序和权威偏见保留最大份额，不能假设训练后偏见消失；部署前应使用类似 DECIBEL 的测试集做专门审计。

  - 同一 backbone 微调出的多个模型偏见差异大，每个模型上线前都需要单独审计，不能用一个模型的结论外推到其他模型。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**  
决策模型（System One）训练用于评判，直接输出每个选项概率，系统根据阈值采取行动。生成式 LLM 评判存在位置、多数、权威、自作者等偏见；决策模型从这些 LLM 骨干训练而来，是否继承偏见、训练如何改变，此前缺乏系统审计。  

**方法关键点**  
审计 20 个决策模型，比较 19 个开放权重模型与其骨干。针对七种偏见，其中六种通过改变一个细节前后读取选项概率来测量；骨干偏好通过盲测成对比较骨干与无关模型的输出来衡量。发布 DECIBEL 测试集、请求与判断，保证可复现。  

**关键结果数字**  
总体上决策模型偏向第一个开放式答案、跟随权威声明、偏好骨干答案。财务问题上，权威支持错误选项使准确率从 79% 降至 53%。训练缩小每种线索效应，但开放式答案顺序和权威保留最大份额；骨干越偏好自身答案，其微调模型也越偏好。同一骨干的不同模型差异大，每个模型需单独审计，尤其是答案顺序和权威偏见。

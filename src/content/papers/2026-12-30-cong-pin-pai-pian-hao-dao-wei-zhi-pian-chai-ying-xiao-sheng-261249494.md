---
title: 'From Brand Preference to Position Bias: How Marketing Claims Reshape LLM Product
  Recommendations'
title_zh: 从品牌偏好到位置偏差：营销声明如何重塑 LLM 产品推荐
authors:
- Xi Chu
affiliations:
- Trine University
arxiv_id: '2612.49494'
url: https://arxiv.org/abs/2612.49494
pdf_url: https://arxiv.org/pdf/2612.49494
published: '2026-12-30'
collected: '2027-01-01'
category: Eval
direction: LLM 推荐中的品牌与位置偏差评测
tags:
- Position Bias
- Brand Preference
- LLM Recommender
- Evaluation
- Marketing Claims
one_liner: 营销声明会削弱 LLM 对已有品牌的偏好，使推荐结果更易受呈现顺序影响
practical_value: '- 在电商/推荐场景中用 LLM 生成或排序产品时，必须做**顺序交换测试**（swap test）：把候选商品 A/B 调换后重新请求，看推荐结果是否翻转。若翻转率高，说明模型有严重位置偏差，不可直接当排序器用。

  - 营销文案（如“经临床验证”“第三方检测”）会显著**削弱品牌先验**，让 LLM 更依赖当前列表中的位置线索。对卖家来说，优化描述可能带来曝光机会，但也意味着推荐结果对展示顺序更敏感，A/B
  测试时应固定位置或随机化展示。

  - 工程上可以在 prompt 中显式加入品牌信息或要求模型先独立评分再比较，减少位置对学生作文的干扰；在生成推荐列表时，可多次随机打乱候选顺序并取多数票，降低单次位置偏差影响。

  - 若用 LLM 做搜索召回或短列表排序，应重点监控**第一位置与第二位置的转化率差异**，尤其是当商品带有营销声明时；该差异可能是位置偏差而非真实用户偏好。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：当卖家在商品描述中加入营销声明后，新品牌可能开始赢得 LLM 的推荐，但这种胜利是否稳定？作者通过交换商品呈现顺序，考察营销声明是否仅仅削弱了原有品牌偏好，使结果被位置偏差接管。

**方法关键点**：研究使用 3 个 LLM（GPT-4o-mini、Claude Sonnet、Gemini Flash），在 2,219 次选择中让模型在成熟品牌（incumbent）与虚构挑战者之间做推荐。实验设计包括：无附加文字基线、挑战者列第一 vs 列第二、公开中英文护肤任务数据集复验，以及 81 组五级属性变化序列下位置选择率差异分析。

**关键结果**：无附加文字时，成熟品牌在 147 次有效选择中全胜；挑战者列第一时，在 90 组比较中的 44 组赢得多数，但其中 19 组在顺序反转后成熟品牌重新获得多数。该现象在 GPT-4o-mini 中最为明显（20 例中 13 例），Claude Sonnet 次之（8 例中 6 例），Gemini Flash 未有此现象。在公开数据集中，挑战者第一位置赢得的 46 例中有 24 例在列第二时失败。此外，位置间选择率平均绝对差在属性第一次提升时最大，说明营销声明对品牌偏好的削弱刚好让呈现顺序成为决定因素。

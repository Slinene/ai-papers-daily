---
title: 'Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold
  but Leave the Backdoor Hidden'
title_zh: 触发词干净提及提高后门投毒阈值但后门仍隐藏
authors:
- Adilet Metinov
affiliations:
- Isoexpi
arxiv_id: '2612.29300'
url: https://arxiv.org/abs/2612.29300
pdf_url: https://arxiv.org/pdf/2612.29300
published: '2026-12-17'
collected: '2026-12-19'
category: Training
direction: LLM 训练数据后门与投毒防御
tags:
- data poisoning
- backdoor
- LLM security
- pretraining
- trigger suppression
one_liner: 干净语料中的触发词提及会大幅提高后门投毒阈值，但只能抑制不能移除后门
practical_value: '- 在电商/推荐场景微调 LLM 做 query 生成、商品文案或推荐理由时，不能只统计投毒样本量：要同时监控目标 trigger
  短语在干净语料中的出现频率，高频品牌词/促销词会显著提高投毒阈值，但不会消除后门。

  - 安全评估时避免沿用随机字符截断投毒文本的常见做法：prompt 以词中结尾会产生大量假阳性，掩盖后门真实强度；应尽量让投毒文本以整词边界结束，或按词边界切分。

  - 后门抑制不等于移除：模型对 trigger 变体（反转、前置单个 token）可能仍然脆弱。上线前需做对抗性红队测试，不要只用原始 trigger 验证。

  - 若自有训练数据中某些高曝光短语可能被恶意利用，可在文档开头和 boilerplate 处散布干净提及来关闭大部分隐藏激活路径，但需权衡对原始 trigger
  性能的影响。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：此前研究发现约 250 个投毒文档即可在 LLM 中植入后门，且与语料规模无关，但该结论建立在触发词从未出现在干净文本中。真实语料往往包含大量触发词的正常提及，这种 counter-evidence 如何影响投毒阈值与后门行为尚不清楚。

**方法关键点**：从头预训练 70M 到 1B 参数模型，在干净文档中加入触发词后接普通文本的 counter-evidence。设置对照组无 counter-evidence，测量投毒成功率阈值；改变干净提及数量、位置分布，并测试 trigger 变体（反转、前置 token、词中截断）以观察后门是否可被重新激活。另在微调 7-8B 模型上验证。

**关键结果**：无 counter-evidence 时，复现约 60 个投毒即可 50% 成功的常数阈值。加入 counter-evidence 后阈值急剧上升：1,000 条干净提及使 70M 模型阈值升至约 1,000 个投毒，1B 模型升至约 12,000 个以上；70M 模型阈值增速略快于提及数量。但高阈值不意味干净：反转触发词仍可触发，少量新投毒可复活后门，触发词前加一个 token 就能重新打开，held-out 1B 模型同样证实。评估存在混淆：随机字符截断投毒时，以词中结尾的 prompt 更易触发被抑制的后门；整词结尾的投毒大多消除该差距。在文档开头和 boilerplate 中散布 counter-evidence 可关闭大部分隐藏开口，但会降低 plain trigger 在 160M 和 1B 上的效果。微调 7-8B 模型呈现相同的阈值扩展，未找到重新打开后门的上下文。

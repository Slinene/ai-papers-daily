---
title: How Often Should ASR Systems Refresh Their Vocabulary? Evidence from Emerging
  Names and Repeated Rare Words
title_zh: ASR 系统该多久更新一次词汇表？来自新兴名称与重复罕见词的证据
authors:
- Guanzheng Wei
- Ziyi Zhao
affiliations:
- Southwest University
- University of Chinese Academy of Social Sciences
arxiv_id: '2612.29323'
url: https://arxiv.org/abs/2612.29323
pdf_url: https://arxiv.org/pdf/2612.29323
published: '2026-12-17'
collected: '2026-12-19'
category: Other
direction: ASR 词汇表刷新与检索增强
tags:
- ASR
- retrieval-augmented
- vocabulary refresh
- emerging names
- pinyin-Metaphone
- frozen models
one_liner: 冻结 ASR 识别新造名称有 45-51% 上限，标题无关的拼音-Metaphone Top-3 检索可提升至 91.7%
practical_value: '- 电商语音搜索/直播口播场景：对新兴商品名、品牌词建立拼音-Metaphone 模糊索引，ASR 输出后接 Top-3 检索重排序或纠错，可大幅修复新词识别，无需重训模型，且假阳性极低（0/20、0/28）。

  - 词表刷新要靠近新品发布窗口：30 天周期收益集中在 launch window（+10.8pp 中大部分在发布前后），建议新品首发前预置词条并做每日增量更新，而不是等待定期批量。

  - 外部可靠词典优于 ASR 自身 hotwords 和 LoRA 微调：论文显示 oracle hotwords 仅 17.0%，而外部词典检索轻松超 90%，且跨
  5,559 有声读物和 held-out LoRA 结果一致，业务上应优先维护高质量商品目录作为 ground-truth 词典。

  - 评估新词识别需剔除序列版本、缩略词、同音词、成熟品牌，构造 PureCoinage 式 benchmark，否则会高估模型真实能力，不利于技术选型。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：新兴名称（如 OpenClaw）在冻结 ASR 中识别困难，词汇表滞后导致替代成音近词（OpenCloud），但更新频率和辅助手段效果不明。

方法：评估 8 个冻结 ASR 模型（Whisper-large-v3、Qwen3-ASR-0.6B/1.7B 等，覆盖 5 架构、2023-2026 发布），在 Horizon 49、Breadth 84、PureCoinage-24 三个基准上测无辅助召回；对比每日目录刷新、无标题 prompt、pinyin-Metaphone Top-3 检索、SeACo-Paraformer hotwords、LoRA 微调。

关键结果：无辅助时自回归模型在 Public 57 仅 45-51%，OpenClaw 家族 28-35%；PureCoinage-24 去除序列版本、缩略词、同音词和成熟品牌后降至 9.7-37.8%。每日目录刷新使 Qwen3-ASR-1.7B 在 Horizon 49 上从 79.2% 升至 90.0%（+10.8pp）。标题无关的 pinyin-Metaphone Top-3 检索在 Breadth 84 上从 45.9% 升至 85.9%（+45.3pp family-weighted，0/28 FP），10k distractors 仍达 71.6%；PureCoinage-24 上提至 91.7%（+53.8pp），0/20 FP，远超 SeACo-Paraformer hotwords 的 17.0%。跨 5,559 有声读物和 held-out LoRA 实验显示，可靠外部词典稳定优于自预测历史与轻量参数更新。

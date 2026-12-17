---
title: 'Words as Coordinates: Replacing Sparse Autoencoders with Counterfactual Lexical
  Bases'
title_zh: 词即坐标：用反事实词汇基替代稀疏自编码器
authors:
- Kaixiang Shu
affiliations:
- Independent Researcher
arxiv_id: '2612.09835'
url: https://arxiv.org/abs/2612.09835
pdf_url: https://arxiv.org/pdf/2612.09835
published: '2026-12-05'
collected: '2026-12-17'
category: LLM
direction: LLM 可解释性 · Counterfactual Lexical Basis
tags:
- Mechanistic Interpretability
- Sparse Autoencoders
- Counterfactual Lexical Bases
- LLM
- Dictionary Learning
- Causal Steering
one_liner: 提出零训练、以词命名的反事实词汇基 CLB，替代 SAE 做 LLM 隐藏状态稀疏分解和因果控制
practical_value: '- 可解释性审计：电商/广告搜索的 LLM 特征（query、商品标题、广告文案）可借鉴 CLB 的“同位置真实语料替换”构造词级方向，无需训练
  SAE 即可做稀疏分解，定位哪些词义坐标被激活，便于线上 case 分析。

  - 稀疏编码器替代：如果业务里已用 SAE 或 probing 做 embedding 可解释或分类，可尝试 CLB + OMP 零训练方案，省去梯度更新与 LLM
  标注，数据量只需万级文章就能达到或超过公开 SAE checkpoint。

  - 可操控生成/去偏：CLB 的命名坐标可以当作轻量 steering vector 使用；在 query 改写、文案生成等 Agent 场景中，通过激活/抑制某些词坐标（如品牌词、品类词、属性词）控制生成方向，可能减少
  LLM 后训练成本。

  - 虽然论文不是推荐/广告模型，但其“词即坐标”思想可迁移到 Semantic ID / 生成式推荐的特征字典构建：用 item 文本中词替换差异构造可解释的稀疏特征基，辅助后续生成或排序模型的特征设计。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：SAE 需要先训练再费时标注，且特征命名依赖 LLM 后处理；作者发现替换自然文本中的单个词能产生跨上下文泛化、可因果调控的方向。

方法：CLB 冻结 Transformer 只前向，以同位置真实语料捐赠词替换目标词，按 canonical word name 和 source role（self/context）平均 shift，构建零训练、天然命名坐标；隐藏状态用 OMP 编码为这些命名方向的稀疏有符号组合。

结果：在 GPT-2 Small、Gemma-2-2B、Llama-3.1-8B 上，CLB 在重建和语言建模对比中赢下 581/600 项对 Gemma Scope/Llama Scope 的对比；只用 8192 篇文章（0.003% tokens）扫平 Gemma 四深度 120/120；同语料下 71/72 面板击败 70 epoch residual SAE。因果上，S=512 全码交换在 Gemma L24/Llama L30 复现 78.7–82.3% 真实残差翻转且精度 >99.6%。

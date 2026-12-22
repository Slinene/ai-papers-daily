---
title: 'Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation
  in Language Model Merging'
title_zh: 权重平均悄然丢弃独占知识：语言模型合并中的保留与分配
authors:
- Jinyu Tian
affiliations:
- Beihang University
arxiv_id: '2612.30467'
url: https://arxiv.org/abs/2612.30467
pdf_url: https://arxiv.org/pdf/2612.30467
published: '2026-12-17'
collected: '2026-12-22'
category: Training
direction: 模型合并 · 知识保留与分配
tags:
- model merging
- knowledge retention
- weight averaging
- catastrophic forgetting
- fact provenance
one_liner: 权重平均合并模型会显著丢失各分支独占事实，预合并曝光分配可将保留率从23-29%提升至69-98%
practical_value: '- 多场景/多任务 LoRA 或专家模型合并前，不要只看整体指标，需用类似 per-fact ΔNLL 的阈值筛选审计各分支独占知识是否丢失，尤其长尾或
  niche 场景。

  - 训练数据分配上，把关键少数样本的曝光预算拆分到多个分支再合并，而非集中在单一分支，可显著提升合并后的保留率（Allocation Law 结论可迁移到多分支训练）。

  - 权重平均本质是共识过滤器，偏向共享能力；对强独占能力（如特定品类/领域知识）的合并，需额外补偿机制或预训练阶段保留。

  - 工程实现可复现 thresholded per-fact ΔNLL 作为合并后知识丢失的自动检测工具，定位被擦除样本后再决定重训或加权融合。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：微调模型权重平均通常在聚合指标上表现不错，但可能掩盖分支独占知识被静默遗忘的问题。合并后的 Llama-3-8B 虽然综合候选条准确率超过两个父模型，却丢失了 33-49% 的父模型独占项。

方法关键点：构建 MergeWorld 可控环境提供事实级 provenance，配合 OLMo-2-1B 干预和五个 1.5B-8B 真实微调合并。提出用阈值化 per-fact ΔNLL 来筛选被丢失的单个事实。

关键结果：等权平均在 MergeWorld 只保留 29-47% 的分支独占事实，而聚合存储父模型损失无法量化或定位这种选择性遗忘。固定设置的 TIES 事后无法挽救集中事实；但预合并训练服从分配定律：将固定每事实曝光预算等分到两个分支，可将 MergeWorld 保留率从 23-29% 提升到 69-98%，OLMo-2-1B 保留率提升 28-32 个百分点。机制研究表明权重稀释和漂移干扰会侵蚀单分支存储的事实，而凹的单分支剂量反应使分裂曝光转化为抗稀释的双分支存储。总体结论：权重平均作为共识过滤器偏向共享能力而丢弃独特事实；训练可控时应做预合并曝光分配，固定检查点则需事实级审计。

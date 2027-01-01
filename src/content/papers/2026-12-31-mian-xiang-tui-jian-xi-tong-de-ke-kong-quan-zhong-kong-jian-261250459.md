---
title: 'WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems'
title_zh: 面向推荐系统的可控权重空间编程框架 WSP4Rec
authors:
- Hongxu Ma
- Hanchen Yang
- Chenghou Jin
- Jiaqi Wang
- Wenqi Rao
- Han Zhou
- Bingzhe Yu
- Renliang Qian
- Jihong Guan
- Peng Jiang
affiliations:
- Fudan University
- Kuaishou Technology
- Tongji University
- Shanghai University of Finance and Economics
arxiv_id: '2612.50459'
url: https://arxiv.org/abs/2612.50459
pdf_url: https://arxiv.org/pdf/2612.50459
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 权重空间编程 · 可控推荐
tags:
- Weight-Space Programming
- Controllable Recommendation
- LLM
- Sparse-Dense Coupling
- Popularity Debiasing
- Zero-Data Editing
one_liner: 理论引导的 LLM 权重空间编程框架，在零数据零前向下实现可控推荐行为编辑
practical_value: '- 在电商/广告推荐策略快速变化（如坑位去偏、特定品类加权、新内容冷启动）时，可直接用 LLM 对已有召回/精排模型权重做静态编辑，绕过反馈数据等待期，适合需要快速调整
  exposure 的场景。

  - 利用推荐模型稀疏 ID embedding 与稠密交互权重耦合中蕴含的统计信息（如 embedding Gram 矩阵、权重路径分析）来指导编辑方向与幅度，比盲目改权重更可控；可抽象为内部工具：对模型权重做静态分析，输出编辑建议。

  - 多目标控制可以将各 objectives 的独立权重更新做加法叠加，无需 joint training 或系数调优，适合快速组合不同业务策略（例如同时做去偏和多样性提升）。

  - 相比后验 scoring rule，权重编辑不仅能改变排序还能影响召回候选，突破 rerank 候选池限制；但 WSP 计算成本远高于 fine-tuning（秒级
  vs 十分钟级），适合离线异步批量编辑或策略快速验证，工程上可先做半自动化尝试。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
推荐系统平台目标（如降低 popularity bias）变化很快，但用户反馈积累慢，传统 fine-tuning 需要等待新标签，后处理 rerank 只能改变已召回候选，无法调整上游检索和排序模型参数。权重空间编程（WSP）由 LLM 直接解释和修改神经网络权重，为解耦模型适应与反馈采集提供了可能。然而推荐模型普遍采用稀疏-稠密混合架构，局部权重编辑会产生全局影响，存在“可编辑但不可控”的鸿沟。

## 方法关键点
- 在零数据、零前向、无梯度约束下，系统评估 LLM 对推荐模型权重的可读性、可编辑性与可控性；LLM 可 100% 识别五种偏好偏向的 checkpoint，但无引导编辑的 joint success rate 只有 64.4%。
- 从稀疏-稠密耦合中推导四条 Weight-Space Reasoning Principles：① Edit Localization（LayerNorm 衰减与乘积路径放大）；② Directional Decoupling（利用 item embedding Gram 矩阵约束排序变化上界）；③ Magnitude Control（基于高斯边际近似的目标增益与 log-loss 漂移）；④ Behavioral Reachability（仿射头部编辑的增益上界）。
- 提出 WSP4Rec：Principle-Guided Programmer (PGP) 生成架构特异的权重更新，Principle-Guided Critic (PGC) 以独立 LLM 会话重新评估并执行 Keep / Rescale / Redesign 三选一操作，两者共享同一原则集，全程仅静态权重分析。

## 关键实验与结果
- 数据集：MIND-large 新闻推荐与 KuaiRec 短视频推荐；架构：MLP、DCNv2、Two-Tower、SeqRanker、RankMixer 五种判别式，以及生成式 TIGER。
- 对比 baseline：全参数/头部/LoRA/Logit-Anchored/Objective-Aware fine-tuning，确定性权重编辑，Weight-Blind，Unguided WSP。
- 主要指标 joint success rate（JSR）：WSP4Rec 在 MIND-large 达 93.3%，KuaiRec 达 88.9%，分别比最强 baseline 高 20.0% 和 13.3%；在零标签下超过所有 fine-tuning 方法（最强 FT 仅 73.3%）。
- 消融显示四条原则缺一不可，单独移除任一原则 JSR 下降 31.1–40.0%；七个不同 LLM 上均有提升，平均 +17.1%。
- 多目标通过独立权重更新直接相加组合，WSP4Rec 在三种组合下平均 JSR 58.3%，三目标组合下比 Unguided WSP 翻倍。
- 检索阶段对比：WSP4Rec 无规则评分即可带来 14.00% Beyond@20，超过全 catalog scoring rule 的 9.02%。

## 核心结论
同一稀疏-稠密耦合既造成局部编辑的全局副作用，也提供足够的统计信息来推导编辑原则，使 LLM 能在零样本条件下实现可控的推荐模型权重改写。

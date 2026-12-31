---
title: 'FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers'
title_zh: FrontierScholar：构建层次化文献百科以导航科研前沿
authors:
- Angqing Jiang
- Jianlyu Chen
- Changxiong Liu
- Peisheng Jin
- Mengyi Hu
- Jingjing Yang
- Rui Tang
- Junwei Lan
- Longzhang Liu
- Yufei Ye
affiliations:
- University of Science and Technology of China
- State Key Laboratory of Cognitive Intelligence
arxiv_id: '2612.48820'
url: https://arxiv.org/abs/2612.48820
pdf_url: https://arxiv.org/pdf/2612.48820
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 文献知识导航与检索
tags:
- Hierarchical Wiki
- Knowledge-Centric Retrieval
- AI Research Agents
- Scientific Discovery
- Recall
- Context Window
one_liner: 将论文库构建为多级知识树与结构化页面，让科研 Agent 层次导航提升召回与新颖性
practical_value: '- 可借鉴「离线结构化蒸馏 + 多级类目树 + 跨文档进展/空白摘要」的架构，将电商商品库或内容库预先组织为知识页，Agent
  按层级导航而非原始向量检索，减少有限上下文窗口下的碎片化检索，提升 RAG 召回与生成质量。

  - 在线轻量接口从宽领域到具体研究线再到底层论文，类似电商类目树+商品的混合导航；对长尾类目或复杂知识体系，可避免一次性检索漏召回，适合搜索推荐场景中的 Agent
  辅助选品、导购或内容选题。

  - 人工验证显示既有检索基准会漏掉有效结果，提示业务中应建立「自动评测 + 人工/离线二次评估」闭环，不能只依赖公开数据集或 recall@k 指标，需验证导航式检索对实际任务覆盖度的增益。

  - 从 paper-centric 到 knowledge-centric 的理念可迁移至商品详情/内容社区：按主题聚合跨商品进展、差异与空白，辅助生成差异化解说、对比推荐或选品理由。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

动机：科研发现依赖针对开放知识缺口的高质量想法，但文献爆炸式增长，基于非结构化集合的传统搜索会窄化探索；AI 研究 Agent 在有限上下文窗口内需反复综合碎片化来源，上游 ideation 成为瓶颈。

方法关键点：FrontierScholar 将文献处理为层次化 wiki。离线阶段，把论文蒸馏成结构化页面，组织进多级研究树，并合成跨论文的进展总结与开放缺口；在线阶段，Agent 通过轻量接口沿层级从宽领域导航到具体研究线和底层论文，实现从 paper-centric 检索到 knowledge-centric 探索的转变。

关键结果：与 web search 和专业 baseline 相比，FrontierScholar 提升论文搜索召回、报告引用覆盖率和提出想法的新颖性。人工验证的重新评测显示，原有搜索基准遗漏了有效论文，层次导航能以高精度恢复被现有检索方法遗漏的相关文献。

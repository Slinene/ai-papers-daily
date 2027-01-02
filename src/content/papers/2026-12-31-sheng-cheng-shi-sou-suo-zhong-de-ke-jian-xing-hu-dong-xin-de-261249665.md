---
title: 'Visibility in Generative Search: The Role of Engagement Signals'
title_zh: 生成式搜索中的可见性：互动信号的作用
authors:
- Shayan Alipour
- Niloufar Naeeni
- Mehdi Kargar
- Morteza Zihayat
affiliations:
- Toronto Metropolitan University
arxiv_id: '2612.49665'
url: https://arxiv.org/abs/2612.49665
pdf_url: https://arxiv.org/pdf/2612.49665
published: '2026-12-31'
collected: '2027-01-02'
category: RAG
direction: 生成式搜索 · RAG 引用偏差
tags:
- Generative Search
- RAG
- Engagement Signals
- Citation Bias
- LLM
one_liner: 展示互动信号使生成式搜索系统更倾向引用高互动内容，偏差以牺牲相关性为代价
practical_value: '- 在 RAG 产品（如 AI 导购、生成式搜索结果）中，若引用/推荐来源时输入包含互动信号（销量、点赞、点击率），LLM 会系统性偏向热门内容，牺牲相关性。建议在
  prompt 设计中对互动信号进行剥离/噪声注入做消融，评估偏置程度。

  - 候选池排序策略很关键：不要默认按 popularity 排序作为 RAG 输入；相关性排序可以缓解 interaction bias，即使展示互动信号，偏置也较小。

  - 对生成式推荐/问答系统上线前，应建立引用分配评估：控制 position/relevance/engagement 三个维度，避免只看 head 内容；可加入反事实测试：同一
  query 下关闭/打开互动信号，观察引用分布变化。

  - 如果业务目标包含长尾内容曝光或新品冷启动，需要显式校正：例如在 prompt 中不暴露互动信号，或后处理重新加权引用得分。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

### 动机
Generative Search Engines (GSEs) 用合成答案与引用面板取代排序链接，引用分配直接决定内容可见性。社交媒体内容普遍附带互动信号（点赞、评论等），但这些信号是否影响引用分配缺少实证。

### 方法
构建受控生成式搜索环境，基于 149K Instagram 帖子、3 个领域，使用 4 个 LLM 和 4 种呈现条件：排名顺序不同、是否展示互动信号。在控制位置、相关性、语言特征后，估计互动信号对引用概率的因果效应。

### 关键结果
展示互动信号使高互动帖子被引用的概率系统性提高；该效应虽适度，但使引用从高相关性来源转向高流行度来源，损害相关性。当候选池也按流行度排序时，偏差显著放大。这表明 GSE 存在把互动信号作为信息价值代理的风险。

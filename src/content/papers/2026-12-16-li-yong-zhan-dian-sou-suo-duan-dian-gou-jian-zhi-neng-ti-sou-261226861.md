---
title: 'WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated
  Search'
title_zh: 利用站点搜索端点构建智能体联邦搜索注册表与基准
authors:
- Michael Dinzinger
- Saber Zerhoudi
- Michael Granitzer
affiliations:
- University of Passau
- Interdisciplinary Transformation University Austria (IT:U)
arxiv_id: '2612.26861'
url: https://arxiv.org/abs/2612.26861
pdf_url: https://arxiv.org/pdf/2612.26861
published: '2026-12-16'
collected: '2026-12-17'
category: Agent
direction: Agent 联邦搜索 · 站点端点发现
tags:
- Agentic Search
- Federated Search
- Site Search
- schema.org SearchAction
- LLM Reranker
- Benchmark
one_liner: 首个用 schema.org SearchAction 构建站点搜索端点注册表，发布站点选择基准，LLM reranker nDCG@10 达
  0.669
practical_value: '- 可借鉴站点搜索端点注册表思路：在电商/广告内部，为不同业务域（商品、内容、UGC、店铺）维护带 URL 模板的搜索接口清单，让
  Agent 按需路由到垂直搜索，弥补统一搜索引擎对长尾/专有内容的覆盖不足。

  - 工具选择即站点选择：用 LLM reranker 对候选搜索端点做相关性排序，效果显著优于 BM25（0.669 vs 0.276）。可以把同样的 reranker
  模块用于 Agent 的工具/API 选择，替代关键词匹配。

  - 利用结构化标记自动发现端点：参考 schema.org SearchAction，在内部平台要求各业务线暴露标准搜索模板，便于自动构建联邦搜索目录，降低人工维护成本。

  - 构建评估集时用 LLM 验证人工查询与标签，可复现该低成本 benchmark 流程，用于迭代站点选择/路由模型。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：LLM Agent 在任务中自主搜索，但通常只调用一个通用 Web 搜索引擎；大量站点自有搜索覆盖了通用引擎未索引或不排名的页面，Agent 缺乏发现和选择这些站点搜索端点的能力。

**方法**：从 schema.org SearchAction 标记（站点声明自身搜索 URL 模板）出发，用 Web Data Commons 2024 发布版构建 WebSearchActions 注册表，覆盖 7,941,993 个声明端点和 6,713,767 个域名；通过测试筛选出 130,484 个可用端点站点，并用 LLM 为站点生成描述。同时发布一个面向联邦搜索中“站点选择”任务的基准，含 586 条查询和经 LLM 验证的相关性标签。

**结果**：通用搜索漏掉大量站点内容——平均 64% 的站点自身 top-10 搜索结果未出现在 Brave 限定站点 top-20 中；在站点选择基准上，LLM reranker 达到 nDCG@10=0.669，而词匹配基线 BM25 仅 0.276。

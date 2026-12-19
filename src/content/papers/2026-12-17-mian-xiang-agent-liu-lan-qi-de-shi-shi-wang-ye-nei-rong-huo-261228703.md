---
title: 'LexBench-Web-Fetch: A Live-Web Content Acquisition Benchmark for Agent-Oriented
  Browsers and Web Tools'
title_zh: 面向 Agent 浏览器的实时网页内容获取基准 LexBench-Web-Fetch
authors:
- Siqi Mai
- Chao Bian
- Baohan Mi
- Linkai Liang
affiliations:
- Lexmount AI
- Tsinghua University
arxiv_id: '2612.28703'
url: https://arxiv.org/abs/2612.28703
pdf_url: https://arxiv.org/pdf/2612.28703
published: '2026-12-17'
collected: '2026-12-19'
category: Eval
direction: Agent 浏览器评测基准 · Live Web Fetch
tags:
- Web Agents
- Benchmark
- Live Web
- Content Acquisition
- Browser Evaluation
one_liner: 提出 LB-WF 基准，用验收契约评估 532 个实时网页抓取任务，揭示请求成功与内容可用间的显著差距
practical_value: '- 抓取评估不能只看 HTTP 200 或文本相似度：引入任务特定的 acceptance contracts，对商品详情页等场景定义必须交付的字段（标题、价格、主图、库存）及其格式，自动化校验“可用内容”而非“请求成功”。

  - 区分 main content 与 full content 两个评估范围：电商推荐展示只需主内容，而竞品监控、评论挖掘需要全内容。分别测量抓取工具在两种范围下的表现，避免用整体相似度掩盖关键字段缺失。

  - 动态网页和访问受限网页是主要瓶颈：在选型 Playwright、Puppeteer 等浏览器自动化方案时，针对自己目标站点类型（JS 渲染、登录态、反爬）做内部基准测试，而不是依赖通用排名。

  - 维护版本化任务集和排行榜：将商品 URL 列表、预期结构化字段作为回归测试资产，每次升级抓取逻辑后自动跑分，保证数据质量可审计、可回滚。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：LLM Agent 在自主搜索、网页浏览和工具使用方面快速发展，浏览器和抓取工具成为连接 Agent 与开放网络的关键基础设施。但已有基准主要关注静态 HTML 提取或端到端 Agent 任务，live-web 内容获取作为独立能力缺乏系统评估；而且成功的 HTTP 请求并不保证返回内容可用。

**方法关键点**：LB-WF 作为 Webstone 框架 Web Fetch track 的基准，v5.0.0 包含 532 个任务，覆盖静态、动态、热门和访问受限网页，以及文章、文档、网页内嵌媒体和直接媒体文件八大类。除 HTTP 状态码和文本相似度外，采用任务特定 acceptance contracts，程序化验证交付的文本、结构化记录、资源链接和文件，并区分 main content 与 full content 两个评估范围。

**关键结果数字**：在五种基于浏览器的抓取配置上实验，发现请求成功与任务合规内容交付之间存在显著差异，且不同任务类别性能波动很大。版本化基准资源和公开排行榜支持透明、可审计的多维比较。

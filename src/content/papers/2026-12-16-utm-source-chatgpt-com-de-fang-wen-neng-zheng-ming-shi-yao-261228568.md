---
title: What does utm_source=chatgpt.com on a visit prove? Measurements on one site,
  December 2026
title_zh: utm_source=chatgpt.com 的访问能证明什么？单站测量（2026年12月）
authors:
- Keisuke Watanabe
affiliations:
- Glasp Inc.
arxiv_id: '2612.28568'
url: https://arxiv.org/abs/2612.28568
pdf_url: https://arxiv.org/pdf/2612.28568
published: '2026-12-16'
collected: '2026-12-26'
category: Other
direction: LLM 流量归因与 UTM 实证
tags:
- UTM tracking
- ChatGPT
- referrer
- web analytics
- attribution
- LLM traffic
one_liner: 单站实验显示 ChatGPT 普遍给答案链接加 utm_source=chatgpt.com 且无 referrer，但该标签不足以证明引用或展示
practical_value: '- 不要把 `utm_source=chatgpt.com` 当成 AI 引用的铁证：论文显示 ChatGPT 会对从未抓取、甚至
  404 的地址生成带该标签的链接，因此单站 analytics 里该标签既不能证明被引用，也不能证明被展示。

  - 归因链路要加可验证标识：在自有落地页/活动页使用服务端生成的带签名参数（如 HMAC 或一次性 token），落地时校验，才能区分真实 AI 平台分发与伪造/污染流量。

  - 处理 AI 助手流量时需接受无 referrer 现状：ChatGPT/Claude 点击无 referrer，传统 referrer 归因失效；建议在关键转化页用专用
  URL 或 first-party cookie + 服务端日志匹配（user-agent/IP 时间窗）辅助判断。

  - 若在推荐/Agent 场景中让 LLM 输出可点击链接，应预置结构化追踪参数，而不是依赖模型自己加 UTM；同时对返回链接做后校验，避免 404/错误地址带标签进入统计。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：公共来源常把 `utm_source=chatgpt.com` 视为 ChatGPT 引用过页面、或链接来自 ChatGPT 回答的证据，但缺少受控验证。

**方法关键点**：在一个小型新网站上，作者预先固定条件并写入带时间戳的仓库，利用自己点击进行测量。测试包括：ChatGPT Web 免费版答案中的链接点击、复制链接打开、共享聊天页链接、将完整地址粘贴进聊天要求返回（三个条件：8 天前 ChatGPT agent 请求过的页面、CDN 日志中无匹配请求的页面、404 地址），并对照 Claude、Perplexity、Gemini 的点击行为。

**关键结果**：ChatGPT 答案链接点击 20/20 带标签且无 referrer（精确 95% 区间 83%–100%）；复制链接 10/10、共享聊天页 3/3 也带标签。粘贴地址返回的链接在三种条件下均 5/5 带标签（各 48%–100%），而自己消息中的原地址不带。因此带标签访问不足以证明 ChatGPT 引用过页面或其 agent 请求过；且标签可被任何人添加，也不能证明链接被 ChatGPT 展示。Claude 点击无标签无 referrer（0/20 和 0/15），Perplexity 与 Gemini 带 referrer 无标签。所有结果仅来自单站点、单账号、单自动化浏览器和数天窗口，属描述性计数。

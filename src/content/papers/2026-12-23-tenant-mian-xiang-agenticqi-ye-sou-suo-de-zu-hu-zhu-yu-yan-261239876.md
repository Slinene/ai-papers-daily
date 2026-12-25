---
title: 'TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering
  in Agentic Enterprise Search'
title_zh: TENANT：面向Agentic企业搜索的租户术语演化与连接器触发元数据框架
authors:
- Subhadip Maji
affiliations:
- Microsoft
arxiv_id: '2612.39876'
url: https://arxiv.org/abs/2612.39876
pdf_url: https://arxiv.org/pdf/2612.39876
published: '2026-12-23'
collected: '2026-12-25'
category: Agent
direction: Agentic Search · LLM路由元数据演化
tags:
- Enterprise Search
- LLM Routing
- UCB1
- DSAT Feedback
- Connector Profile
- Metadata Evolution
one_liner: 用失败query反馈与UCB1共享奖励，在线演化300-token路由元数据，弥合企业搜索的别名缺口
practical_value: '- 可复用到电商/Agent的多入口路由：把类目/店铺/API工具的metadata profile当作可演化资源，用LLM从商品描述或用户搜索日志抽取alias+category；不重训排序模型，按日/周更新profile即可贴近组织黑话。

  - UCB1 shared-reward很适合budget-constrained的标签/描述符选择：同一route命中的多个标签都获得同一click reward，配合硬token预算按UCB淘汰低分项；论文中比Thompson
  Sampling稳定（F1差2.0%），比epsilon-greedy方差小（F1差5.0%）。

  - 失败query挖掘是低成本新词/新意图来源：只取DSAT流量中LLM判定relevant的query-document对生成新描述符，比全量query挖掘便宜且安全；电商可做无结果搜索词→类目/属性alias自动补全。

  - Diversity-preserving clustering用约30%数据覆盖长尾意图：Spherical K-Means++加centroid相似度约束，抽取representative
  docs喂给LLM，避免token与延迟超限；可用于大规模商品库的profile冷启动。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：企业搜索的意图路由依赖静态admin metadata，存在别名缺口：租户内部把ServiceNow叫HelpMeNext时无法触发；而eyes-off隐私约束禁止人工训练per-tenant模型，静态配置随组织黑话快速漂移而失效。

**方法关键点**：
- 离线双层：先用diversity-preserving spherical K-means++对connector文档/历史query做聚类采样，再用LLM抽取categories/aliases，形成300-token的Connector Profile；
- DSAT反馈：约1%失败query，通过LLM在代表性文档集上做relevance check（F1=0.929），只保留正例批量生成新描述符；生成后经独立LLM judge过滤PII/不安全内容，不跨租户共享；
- UCB1 MAB：每个描述符为arm，routed profile内所有arm共享click reward，T用总搜索量，新arm冷启动优先；在300 token约束下按UCB排序，移除最低分description直到满足预算；日级更新、κ=0.10最优。

**关键结果**：8 connectors、90,380 queries；离线macro-F1相对生产baseline +21.54%，静态LLM抽取+10.77%；随机替换diversity clustering掉6.33 F1，替换UCB1为static refresh掉5.06。5租户两期四周随机A/B：Phase I CTR +28.2%、DSAT −24.5%；Phase II增量CTR +23.8%、DSAT −34.4%；复利估算CTR +58.7%、DSAT −50.5%；扩展113 tenants得到CTR +61.3%、DSAT −51.9%。

**一句话**：不要改query或重训router，用失败query + 共享click reward离线演化300-token路由metadata，是隐私兼容地修复企业内部黑话/别名缺口的有效路径。

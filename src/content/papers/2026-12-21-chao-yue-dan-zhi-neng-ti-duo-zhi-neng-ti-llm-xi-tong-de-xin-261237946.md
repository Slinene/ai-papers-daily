---
title: 'Beyond a Single Agent: Information-Flow Control Against Prompt Infection in
  Multi-Agent LLM Systems'
title_zh: 超越单智能体：多智能体 LLM 系统的信息流控制防御
authors:
- Marlena Flüh
- Tolga Erdönmez
- Johannes Lohmöller
- Soo-Yon Kim
- Sandra Geisler
- Daniel Truhn
- Klaus Wehrle
- Jan Pennekamp
affiliations:
- Communication and Distributed Systems, RWTH Aachen University, Germany
- Data Stream Management and Analysis, RWTH Aachen University, Germany
- Diagnostic and Interventional Radiology, RWTH Aachen University Hospital, Germany
- Center for Computational Life Sciences, RWTH Aachen University, Germany
arxiv_id: '2612.37946'
url: https://arxiv.org/abs/2612.37946
pdf_url: https://arxiv.org/pdf/2612.37946
published: '2026-12-21'
collected: '2026-12-26'
category: MultiAgent
direction: 多智能体安全 · 信息流控制
tags:
- prompt injection
- multi-agent systems
- information-flow control
- taint tracking
- LLM security
- benchmark
one_liner: 用全局引用、taint tracking 与信任分级通信，把多智能体 prompt infection 攻击成功率压到 0.6% 以下
practical_value: '- 在电商多 Agent 工作流（商品理解、广告文案、客服、订单处理）中，把外部检索到的用户评论、商品详情、三方数据视为不可信，不直接拼进高权限模型上下文；可借鉴
  MASIF 用不透明引用/全局变量传递，降低 prompt infection 跨节点扩散。

  - 对 Agent 间消息做信任分级：低信任源只能通过 schema 校验返回结构化字段，禁止自由文本进入后续 LLM 调用；此边界可放在支付、发券、改库存、投放出价等高危工具前，实现与模型无关的兜底。

  - 借鉴全局 taint tracking + ABAC 思路，在现有 function calling/工具网关层给所有数据打来源标签，执行敏感工具前检查参数是否含
  untrusted 标签；这比单纯提示词约束可靠，且工程侵入性较低。

  - 可复用 Massette 的评测思路：构造跨 2-4 个 Agent 边界的注入任务，量化端到端 ASR，用于上线前红队测试；业务侧可仿照 AgentDojo
  自建电商场景安全回归集。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：多智能体 LLM 系统中，prompt injection 会通过常规的 Agent 间消息传播，形成 prompt infection；攻击者可利用 Agent 间信任造成数据外泄和未授权操作。现有架构级防御如 FIDES、CaMeL 只做单 Agent 内的信息流控制，数据跨 Agent 后会丢失 untrusted 标签，导致防御失效；而把所有 Agent 间消息都视为不可信，又会严重限制正常协作。

方法关键点：MASIF 把 IFC 从单 Agent 扩展到多 Agent，包含三个机制：一是全局变量存储，让 Agent 以 opaque references 交换不可信内容，避免直接拼接自由文本；二是全局 taint tracking 结合 attribute-based access control；三是信任差异化通信，受信 Agent 转发引用，非受信 Agent 只能通过 schema 强制边界交互。整体目标是阻止攻击者控制的自由文本进入任何受信 Agent 的特权上下文，且不依赖具体模型。

关键结果：论文引入 Massette 基准，将 AgentDojo 扩展到多智能体设置，包含三个套件，其中临床决策支持套件覆盖最多四个 Agent 边界的注入任务。在三个 open-weight 模型上，MASIF 将攻击成功率降到至多 0.6%；增加 per-tool argument rule 后达到 0%。

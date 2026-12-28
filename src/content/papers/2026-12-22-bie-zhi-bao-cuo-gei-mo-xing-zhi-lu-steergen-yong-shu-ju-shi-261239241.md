---
title: 'Don''t Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM
  agents with data-temporal policies'
title_zh: 别只报错，给模型指路：SteerGen 用数据时序策略引导 LLM 智能体
authors:
- Debangshu Banerjee
- Hrishi Sunder
- Changming Xu
- Gagandeep Singh
affiliations:
- University of Illinois Urbana-Champaign
arxiv_id: '2612.39241'
url: https://arxiv.org/abs/2612.39241
pdf_url: https://arxiv.org/pdf/2612.39241
published: '2026-12-22'
collected: '2026-12-28'
category: Agent
direction: Agent 工具调用策略引导与运行时验证
tags:
- LLM Agents
- Runtime Verification
- Policy Language
- Corrective Feedback
- Tool Calls
- Guardrails
one_liner: 提出 WO-TDL 策略语言与监控算法，在动作违规时生成可操作纠正反馈，任务完成率最高提升 18.4 个百分点
practical_value: '- 在电商客服、订单处理、售后退款等 Agent 流程中，借鉴 WO-TDL 声明式策略语言把关键业务规则（如用户身份、价格、动作顺序）显式化，替代仅靠
  prompt 约束或事后检查，降低违规风险和任务放弃率。

  - 当 Agent 动作被策略拒绝时，返回“可操作反馈”而非简单拒绝：给出替代参数、前置动作序列、解释为何当前动作不可能完成，能显著减少重复错误和任务中断。

  - 利用“写一次”事实（write-once）属性：事务中不变的关键数据可以预计算合规性检查，在线监控开销低，适合高并发电商场景。

  - 对工具响应做对抗性鲁棒验证：判断 Agent 在环境任意返回下是否能保证合规结束，适用于支付、库存等关键链路，提升容错能力。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：LLM 智能体执行客户支持、预订等多步工具调用任务时，必须遵循领域策略。现有 guardrails 忽略动作的未来后果，拒绝后缺乏有效指引，导致模型放弃任务或反复犯错。

**方法**：设计声明式策略语言 WO-TDL，显式表达动作顺序与数据值关系，核心观察是某些事实（如认证用户身份、订单价格）在一次事务中保持不变。作者证明对每个 WO-TDL 策略都能判定一个动作是否保留合规完成的可能性，并预计算检查以实现在线高效监控。当动作被拒绝时，算法生成可操作反馈，包括替代参数、前提动作短序列、以及解释为何期望动作不可实现。还扩展处理对抗性工具响应，判定智能体能否保证无论环境返回什么都合规结束。实现了 SteerGen 系统，在 τ2-bench 和 MANTRA 基准上用前沿 GPT 模型和一个开放权重模型评估。

**结果**：SteerGen 相比最强基线，任务完成准确率最高提升 18.4 个百分点。

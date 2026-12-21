---
title: 'vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture'
title_zh: vHarness：基于微内核架构形式化验证 AI Agent 控制框架
authors:
- Hengbin Zhang
- Dong Du
- Erhu Feng
- Ming Fu
- Yubin Xia
- Haibo Chen
affiliations:
- Institute of Parallel and Distributed Systems, Shanghai Jiao Tong University
- Engineering Research Center for Domain-specific Operating Systems, Ministry of Education,
  China
- Fields Lab, Huawei
arxiv_id: '2612.20556'
url: https://arxiv.org/abs/2612.20556
pdf_url: https://arxiv.org/pdf/2612.20556
published: '2026-12-12'
collected: '2026-12-21'
category: Agent
direction: Agent harness 异步安全与形式化验证
tags:
- Agent Harness
- Formal Verification
- Async Safety
- Microkernel
- Verus
- LLM Agents
one_liner: 用微内核架构隔离并形式化验证 Agent harness 的关键控制逻辑，阻断取消、回调、热更新导致的异步安全 bug
practical_value: '- 在电商购物助手、广告投放 Agent、搜索推荐 Agent 的工具调用链路里，把控制状态串行化到一个同步内核，LLM 流、插件、OS
  子进程留在异步服务侧，可有效避免多工具并发时的取消/回调竞态。

  - 对工具执行引入“单次有效 capability + epoch 版本号”：取消或切分支时只递增 epoch，不等待子进程退出，迟到结果直接丢弃，防止重复扣费、重复写库或错误触发广告操作。

  - 插件/工具热更新不要原地改共享对象，用 shadow table 暂存新版本，等当前轮次和依赖插件 drain 后再提交，降低线上热更导致的不可用；DSH
  的 peer-plugin 依赖图处理方式可直接参考。

  - 工程上可以用 Wasm 模块承载 verified kernel，通过整数描述符传递消息而非复制大文本，减少跨边界开销，适合现有 JS/TS Agent 栈渐进接入；提交级
  journal 合并 fsync 能降低持久化开销。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**  
Agent harness 控制 LLM 能看什么、能执行什么，其异步 bug 不会直接崩溃，而会静默破坏推理与本地执行：结果错配会让 Agent 重复工作烧 token，未撤销的工具调用会在用户取消后继续改文件。现有 Pi、DeepSeek Harness 在 await 点持续暴露共享控制状态，88.8% 的核心修复集中在 prompt 配对、工具中介、插件生命周期三类，且反复出现在同一批热点文件。

**方法关键点**  
- 按微内核思想把 harness 拆成 unverified services 和 formally verified kernel，关键状态私有化，服务只能通过窄接口请求控制决策。
- 四个 OS 式抽象：AgentTask 跟踪任务阶段、配额和单调 epoch；ContextSpace 分离 append-only 历史与 active prompt view；ActionCap 是单次、不可伪造的工具执行凭证；ExtensionDomain 管理插件生命周期与依赖。
- 异步中断用 epoch fencing：取消时只递增 epoch 并写 cancellation marker，不等待子进程退出；迟到回调因 epoch 不匹配被丢弃，避免污染后续 prompt。
- 验证分三层：interrupt-safe causal refinement 保证每次内核调用对 committed/in-flight 状态的模拟；trace induction 把不变量提升到任意调用序列；compositional host verification 通过 13 条 adapter rules 把内核保证扩展到 OS 启动、磁盘写入等外部效果。
- 采用 split-kernel：common vHarness 提供共享中介逻辑，veriPi/veriDSH 只写薄薄一层 harness 特定策略，分别接入 Pi 和 DeepSeek Harness。

**关键实验**  
实现为 14,320 行 Rust/Verus 可执行验证代码，编译为 in-process Wasm。在 Pi 和 DSH 上，全部 17,719 个 upstream tests 通过，63 个评估故障场景全部拦截，历史 bug 中 440/846（52.0%）被阻断，增加约 1 ms turn 延迟（端到端开销 <0.5%）。验证强度：21,875 行单步 spec/proof + 2,391 行 trace/host composition，Verus 348.6 s 完成 1,989 个 proof checks。

**最值得记住的一句话**  
把 Agent harness 的安全关键控制逻辑做成微内核式 verified kernel，用 epoch fencing 丢弃迟到回调，是消除异步取消、热更新和崩溃引发状态污染的一条可比工程路径。

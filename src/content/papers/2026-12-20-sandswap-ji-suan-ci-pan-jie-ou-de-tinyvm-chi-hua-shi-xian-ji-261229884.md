---
title: 'Sandswap: Compute-Disk Decoupled tinyVM Pooling for Millisecond AI Agent Sandboxes'
title_zh: Sandswap：计算-磁盘解耦的 tinyVM 池化实现毫秒级 AI Agent 沙箱
authors:
- Chaoyi Huang
- Gangyi Luo
arxiv_id: '2612.29884'
url: https://arxiv.org/abs/2612.29884
pdf_url: https://arxiv.org/pdf/2612.29884
published: '2026-12-20'
collected: '2026-12-24'
category: Agent
direction: Agent 沙箱基础设施优化
tags:
- AI agents
- sandboxing
- tinyVM
- virtio-fs
- compute-disk decoupling
- low latency
one_liner: 提出无状态 tinyVM 池与 virtio-fs 热切换根文件系统，将沙箱启动延迟降至毫秒级
practical_value: '- 在构建 LLM Agent 工具执行环境（如推荐/广告场景中的数据分析、特征计算、策略仿真）时，可采用无状态执行槽 + 按需挂载用户态文件系统的架构，避免每次调用都启动完整
  VM 或容器，将工具调用延迟从数百毫秒压缩到 1-2ms。

  - 计算与磁盘解耦的做法值得借鉴：保持一个温热的干净 tinyVM 池，通过 virtio-fs 热切换不同 agent 的 rootfs，实现高并发复用；单个执行槽可支撑
  50-100 次/秒的真实流量复用，适合短生命周期、高频率的工具调用。

  - 工程实现上可参考其异步 swap-out（约 3.1ms）、最小化 PID 1、定制 hardened kernel、四层隔离栈等设计，在保证安全隔离的同时降低切换开销；若现有系统使用微
  VM 或容器，可评估引入 pool 和状态热切换来优化冷启动。

  - 适用边界：该方法主要面向毫秒级短任务，若工具执行时间较长（秒级），收益会减弱；但电商搜索推荐 Agent 中大量轻量级操作（读配置、写日志、小规模数据处理）正属于此类。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：AI Agent 循环中 LLM 推理耗时秒级，而工具执行仅毫秒级（如 Python 文件读写 1.1-1.3ms）。传统有状态沙箱（如 E2B、Agent Substrate）恢复微 VM 需 500-570ms，导致 99% 以上计算时间浪费在状态切换而非实际工作。

**方法关键点**：提出 Sandswap，采用计算-磁盘解耦的 tinyVM 池化架构。tinyVM 不是更小的 microVM，而是无状态、硬件隔离的执行槽：运行定制 hardened Linux 内核，无持久磁盘，仅驻留 PID 1 Warden。系统保持一个干净的 warm tinyVM 池，通过 virtio-fs 热切换每个 agent 的 SandFS（rootfs）来接入不同用户状态，实现执行环境的快速复用。四层隔离栈保证安全。

**关键结果**：Warm gateway P95 延迟 0.88-0.96ms，cold P95 1.99-2.19ms，异步 swap-out 约 3.1ms；单个 tinyVM 在理想 pacing 下可达 183 次复用/秒，实际流量下 50-100 次/秒。在裸机 Claude Code 运行中，Sandswap 层总开销仅 8.2ms（6 次调用，平均 1.37ms/次），占 agent loop 不足 0.1%。

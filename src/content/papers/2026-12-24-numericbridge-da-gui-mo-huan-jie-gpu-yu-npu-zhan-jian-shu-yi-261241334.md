---
title: 'NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU
  Stacks at Scale'
title_zh: NumericBridge：大规模缓解 GPU 与 NPU 栈间数值差异
authors:
- Xinyuan Xie
- Zheng Yu
- Ruijie Zhang
- Yibo Feng
- Peizheng Yuan
- Yexing Zhang
- Xinfei Deng
- Shuncai Wang
- Liang Zhang
- Tian Ding
affiliations:
- Shenzhen Loop Area Institute
- The Chinese University of Hong Kong, Shenzhen
- Sun Yat-sen University
- Shenzhen Research Institute of Big Data
- Huawei
arxiv_id: '2612.41334'
url: https://arxiv.org/abs/2612.41334
pdf_url: https://arxiv.org/pdf/2612.41334
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: LLM 基础设施数值一致性诊断 Agent
tags:
- LLM
- GPU-NPU
- Numerical Discrepancy
- Autonomous Agent
- Infrastructure
one_liner: 开源 Agent 框架 NumericBridge 自动诊断并修复 GPU/NPU 间 LLM 数值差异，覆盖推理/SFT/RL
practical_value: '- 将“数值差异排查”流程产品化为 agent 任务：复现脚本、环境锁定、输出对比、自动定位算子（如二分法找出不一致层），可节省跨硬件部署
  LLM 的适配时间。

  - 借鉴其“案例库 + 修复模板”机制：业务内遇到 GPU/NPU 或不同框架导致的推荐/搜索模型输出不一致，将复现步骤、log diff、修复 patch 沉淀成可检索案例，后续用
  LLM 复用。

  - 在生成式推荐/搜索 agent 中，若涉及跨 NPU 推理或端侧部署，可内置数值一致性校验（如 KL divergence 或 token mismatch
  阈值）作为上线 gate。

  - 该工作验证了用自然语言驱动 agent 完成排障与提 PR 的工程可行性，对内部 ML infra 自动化有参考价值；但业务算法团队需要额外投入适配自身栈的测试环境和工具链。'
score: 6
source: arxiv-cs.LG
depth: abstract
---

**动机**  
在大模型从 GPU 迁移到 NPU 栈时，即使 checkpoint 和 prompt 相同，也可能产生不同 next-token 预测和参数更新；批大小、算子实现等都会引入差异。复现、定位、修复这些差异耗时，且新用户往往不知道改什么。

**方法关键点**  
NumericBridge 是一个开源框架，覆盖 inference、SFT、RL 的数值差异诊断与缓解。给定自然语言请求，agent 可自主适配两套环境、运行实验、定位根因、实现并验证修复，并草拟上游 PR。社区采用共享案例机制：开发者贡献 measurements、tests、fixes，后续 agent 可复用。

**关键结果**  
截至 2026 年 12 月，NumericBridge 社区已记录 1,109 个案例、677 个 issues、279 个已验证修复；贡献者向 21 个上游项目提交 45 个 PR/MR，其中 3 个已合并。

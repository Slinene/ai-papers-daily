---
title: Agent Memory Scaling Laws for Verified Trainium Kernel Generation
title_zh: Agent 记忆规模法则：面向可验证 Trainium 内核生成
authors:
- Simran Kaur
- Evan Becker
- Benjamin Bowman
- Aditya Golatkar
- Alessandro Achille
- Wei Xia
- Stefano Soatto
affiliations:
- AWS Agentic AI
- Princeton University
arxiv_id: '2612.04978'
url: https://arxiv.org/abs/2612.04978
pdf_url: https://arxiv.org/pdf/2612.04978
published: '2026-12-02'
collected: '2026-12-17'
category: Agent
direction: Agent 记忆/课程与验证式代码生成
tags:
- Agent Memory
- Curriculum Learning
- Formal Verification
- Scaling Laws
- Kernel Generation
- In-Context Learning
one_liner: 研究上下文课程大小与构成如何影响验证式代码生成搜索成本，发现任务相关课程带来近似幂律加速并可用似然变化评分预选示例
practical_value: '- 在 Agent 系统中构建任务相关的历史成功案例库，可以像外部 memory 一样降低后续搜索成本；随着库规模增长，可预期获得对数级加速，适合做容量规划。

  - 用「示例对未完成目标程序似然的变化」作为离线评分，在运行搜索前筛选 in-context examples，避免在线试错；该思路可直接迁移到 RAG 的 passage
  选择、少样本 prompt 排序或推荐系统的 item memory 召回。

  - 将验证器通过率与输出 token 成本作为 Agent 质量指标，比单纯 solution rate 更敏感，可用于 A/B 测试或在线预算分配。

  - 弱 Agent 通过任务相关课程能明显提升 solve rate，提示在业务中可以用更精的外部记忆补偿模型能力不足，降低对高配模型依赖。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：代码 Agent 常产生大量代码但缺乏可信度；正式验证通过强制代码满足规约来保障可靠性，但使得求解时间成为区分 Agent 质量的关键指标。本文研究 in-context 课程（即外部记忆）的大小与构成如何影响验证式代码生成的搜索成本。

**方法关键点**：在迭代式 Trainium 内核生成任务上，使用 Rust 形式验证器和固定验收检查，以输出 token 作为搜索成本。课程由历史上成功验证的内核组成，对比任务相关课程与通用验证代码。额外提出基于「示例如何改变未完成目标程序似然」的评分，在运行搜索前筛选示例。

**关键结果**：任务相关课程在课程大小与 log 加速之间呈现近似幂律关系，优于通用验证代码；该幂律指数可视为课程与目标任务之间算法互信息的经验增长率。精选课程相比无课程达到约 2.9× 输出 token 加速；最低求解成本（含课程 prefill）降低 52%。似然变化评分能强预测下游加速。课程还提高弱 Agent 的求解率，并在固定搜索预算下生成更快的可执行内核。

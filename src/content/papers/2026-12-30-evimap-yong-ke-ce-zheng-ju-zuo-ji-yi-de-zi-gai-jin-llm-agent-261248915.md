---
title: 'EviMap: Measured Evidence as Memory for Self-Improving LLM Agent Harnesses'
title_zh: EviMap：用可测证据作记忆的自改进 LLM Agent 基座优化
authors:
- Yan Zhan
- Ziteng Feng
- Yuxiang Xie
- Zhenyu Cui
- Mengkai Hou
- Wanting Zhang
- Tingyuan Zhu
- Xin Wang
- Yunze Song
- Shaobo Liu
affiliations:
- Peking University
- University of Science and Technology of China
- Southeast University
- Institute of Science Tokyo
- National University of Singapore
arxiv_id: '2612.48915'
url: https://arxiv.org/abs/2612.48915
pdf_url: https://arxiv.org/pdf/2612.48915
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 自改进 · 证据驱动 harness 优化
tags:
- harness optimization
- agent memory
- self-improvement
- credit assignment
- LLM agents
- selection bias
one_liner: 用共享任务历史区分整体收益与可靠修复，优化 agent harness 并减半选择偏差
practical_value: '- 在自动优化 prompt / tool / 策略 pipeline 时，不要只记录「改后成功了」；为每个任务维护历史成功次数和估计成功率
  p_it，收益 = 实际结果 - p_it，避免把偶然成功当成有效改进。

  - 把离线评估任务分成 stable pass / stable failure / unstable 三类采样：stable pass 检测回归，stable
  failure 验证修复，unstable 捕获波动；这种分层评估设计可直接迁移到电商搜索/推荐 Agent 的候选策略筛选。

  - 对候选改进强制 rerun 一次并平均打分，可把选择偏差减半；工程上可要求 rerun gain > 0 且均值超过阈值，防止单次波动进入生产配置。

  - 显式做 credit assignment：只有历史多次一致失败且修复后连续两次成功，才确认修复；否则只记整体收益，不把未验证修复传给后续迭代，避免错误信用累积。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

**动机**

递归自改进中，agent 编辑 harness（prompt、tools、控制逻辑）后首次解决任务时，如何记录这个编辑？直接记入 diary 会错误归因：原 harness 可能在重试中也能成功。作者独立重测 63 个 apparent fixes，发现即使所有先前尝试都失败，原 harness 平均 pass rate 仍有 31.9%，编辑只赢 12/23。错误信用会传导到后续编辑，累积偏差。

**方法关键点**

EviMap 维护共享记忆 M_t = (H_t, L_t)：H_t 记录每个任务所有运行的历史、成功标志和 trace；L_t 记录每个编辑改动的组件、失败模式和确认/未确认修复计数。

- 用 Jeffreys prior Beta(1/2,1/2) 估计每个任务的成功率 p_it = (k_it + 0.5)/(n_it + 1)。
- 任务分为 stable pass、stable failure、unstable 三类，screening 集合从三类采样。
- 编辑评估的 gain 为 G_r = Σ(s_it - p_it)，以历史成功率为基线，而非简单比较 edit 前后。
- 对 leader 编辑 rerun 一次，要求 G2 > 0 且两次均值 ≥ σ_t/2；理论证明均值化可把选择偏差减半。
- 确认修复要求：至少两次先前结果一致失败，且编辑后两次运行都逆转结果；否则只记整体收益。
- 第三类 proposal 引导关注最大失败模式 m* 和最少尝试的组件组合。

**关键实验**

在 OfficeQA、BrowseComp-Plus、AppWorld 上对比 Meta-Harness、Edit ledger、AFlow、GEPA、Reflexion。EviMap 平均 test accuracy 在 OfficeQA 上为 64.8%（Meta-Harness 58.5%，+6.3pp），BrowseComp-Plus 上 41.7%（Meta-Harness 33.1%，+8.6pp），AppWorld Challenge 上两者相近。固定评估规则下，diary 输入换为 evidence map 后，OfficeQA 从 62.6% 提升到 64.8%，且 map 最低分 64.3% 超过 diary 最高分 63.6%。

**最值得记住的一句话**

一个编辑让任务从失败变成功，不等于修复了失败；要用历史成功率作基线、重跑两次验证修复，并把整体收益与单点确认分开。

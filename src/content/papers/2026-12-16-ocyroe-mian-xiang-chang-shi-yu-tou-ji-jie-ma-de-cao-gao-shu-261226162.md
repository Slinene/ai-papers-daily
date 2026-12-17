---
title: 'Ocyroe: Learning and Verifying Draft Trees for Long-Horizon Speculative Decoding'
title_zh: Ocyroe：面向长时域投机解码的草稿树学习与验证框架
authors:
- Hui Zeng
- Xinran Wei
- Wenxuan Hou
- Zixiang Wei
- Xuwen Xiang
- Hui Li
- Tianyang Zheng
- Fusong Ju
- Huanhuan Xia
- Pengfei Yang
affiliations:
- Xidian University
- Zhongguancun Academy
- Zhongguancun Institute of Artificial Intelligence
- Fudan University
- National Key Laboratory of Advanced Communication Networks
arxiv_id: '2612.26162'
url: https://arxiv.org/abs/2612.26162
pdf_url: https://arxiv.org/pdf/2612.26162
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 推理加速 · 投机解码草稿树
tags:
- Speculative Decoding
- Draft Tree
- LLM Inference
- Tree Attention
- Long-Horizon Generation
- Lossless Speedup
one_liner: 通过校准草稿树训练与拆分注意力验证，实现长时域无损投机解码最高4.19倍加速
practical_value: '- 若线上服务 LLM-based 推荐/Agent 且开启 thinking mode，现有 tree-based speculative
  decoding（EAGLE-3、Domino 等）会损失 32%–48% 加速；Ocyroe 的校准草稿树训练 + 拆分验证可作为推理引擎升级路径，保持长 CoT
  与长上下文下的无损加速。

  - 草稿树训练可复用：从完整轨迹的 soft target distribution 蒸馏，同时监督 candidate token selection 与 path-conditional
  branch scoring；适合在电商/搜索域训练小 draft model，保证长 query 改写、商品文案生成过程中的概率校准。

  - 验证端 trick 值得借鉴：将 tree attention 拆成 unmasked prefix pass 与 masked suffix pass，再
  log-sum-exp 合并，mask 只作用于紧凑草稿树而非完整上下文；对推荐场景中长用户历史、长 catalog 上下文的并发 serving 降延迟尤其有用。

  - 可迁移结论：在 Qwen3-4B/8B/14B 的 reasoning、coding、agent benchmarks 上最高 4.19× lossless
  speedup，适合作为长时域 Agentic RecSys 降低 GPU 成本、提升吞吐的参考配置。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：树型投机解码在长时域生成（长上下文、长输出、thinking mode）下面临两个瓶颈：草稿树概率未校准，有限树预算会丢弃高概率 continuation；统一 masked verification 的延迟随上下文长度与并发上升。现有 parallel block / tree drafter 在 thinking mode 下速度损失 32%–48%。

**方法关键点**：Ocyroe 在训练与验证两端分别改进。训练侧从完整轨迹的 soft target distribution 蒸馏草稿树模型，同时监督 candidate token selection 与 path-conditional branch scoring，使草稿概率在整个长生成过程中保持校准。验证侧将 tree attention 拆成 unmasked prefix pass 与 masked suffix pass，再通过 log-sum-exp 合并，把 tree mask 限制在紧凑草稿树而非完整上下文。

**关键结果**：在 Qwen3-4B/8B/14B 的 reasoning、coding、agent benchmarks 的 thinking mode 下，Ocyroe 取得最高 acceptance length，相对 AR 最高 4.19× lossless speedup；长上下文与并发 serving 下增益明显。

---
title: 'EvolvingResearch Benchmark: How Well Do Deep Research Agents Adapt to Evolving
  User Requirements?'
title_zh: 多轮Deep Research Agent适应动态需求评测基准
authors:
- Xiangjin Hu
- Shaoxiong Yang
- Yibo Fan
- Jun Xu
- Mengshu Sun
- Xingyu Lu
- Wen Zhang
- Huajun Chen
- Jun Zhou
affiliations:
- Zhejiang University
- ZJU-Ant Group Joint Lab of Knowledge Graph
- Ant Group
- Nankai University
arxiv_id: '2612.41016'
url: https://arxiv.org/abs/2612.41016
pdf_url: https://arxiv.org/pdf/2612.41016
published: '2026-12-24'
collected: '2026-12-26'
category: Eval
direction: Agent 多轮评测与适应性分析
tags:
- Deep Research Agents
- Multi-turn Benchmark
- Evolving Requirements
- Evaluation
- ReAct Harness
one_liner: 构建EvolvingResearch多轮基准，发现前沿模型在需求演变中的适应不均衡与范围合规缺陷
practical_value: '- 在对话式购物/搜索Agent评测中，引入需求演化的四类场景（深化、撤回、方向切换、混合）构造回归测试集，避免单轮固定指标掩盖适应性失败；尤其方向切换时，须检查范围合规（如用户从“买鞋”切换为“买包”后是否停止推荐鞋）。

  - 将输出按“持续需求满足、新增需求满足、范围合规”三维度分别打分，能定位模型在不同阶段的具体缺陷，可迁移到电商导购Agent的多轮评估，指导优化重点。

  - 采用预定义query序列和turn-specific criteria，保证跨模型公平比对和可复现，适合作为LLM Agent迭代时的自动化回归测试框架。

  - 共享ReAct harness统一工具调用与观测，业务中可借鉴此方式搭建内部Agent评测平台，降低横向比较不同LLM的工程成本。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：现有 deep research agents 评测多针对固定需求的单轮任务，但真实用户会在研究过程中修改需求，适应性未被充分评估。

**方法关键点**：基于 DRACO 任务和原始 rubrics，构造 EvolvingResearch 多轮 benchmark。包含 150 个多轮研究任务、543 个标注轮次，覆盖四类场景：需求深化、需求撤回、方向切换、混合。每个任务配有一套跨模型共享的预定义用户查询序列，以及轮次特定的三个评估维度：持续需求满足、新增需求满足、范围合规。使用 5 个前沿模型在共享 ReAct 框架下测评。

**关键结果**：模型对需求变化的适应不完整且不均衡。不同模型在不同场景和维度下优势各异；范围合规是共同弱点，方向切换时尤为突出。轮次分析显示：持续需求满足可能随任务变化而下降，用户回到之前需求时，已满足过的需求可能不再被正确响应。评测代码已开源。

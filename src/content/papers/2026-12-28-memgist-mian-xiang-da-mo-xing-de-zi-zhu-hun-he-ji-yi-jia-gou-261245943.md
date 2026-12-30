---
title: 'MemGist: Towards Autonomous Hybrid Memory for Large Language Models'
title_zh: MemGist：面向大模型的自主混合记忆架构
authors:
- Kaining Liu
- Wuqiang Zheng
- Xiang Yu
- Wenjie Wang
- Sunhao Dai
- Xinyu Lin
- Siqi Wu
- Yang Zhang
- Fuli Feng
- Xiangnan He
affiliations:
- University of Science and Technology of China
- Nanyang Technological University
- National University of Singapore
- University of Missouri–Columbia
arxiv_id: '2612.45943'
url: https://arxiv.org/abs/2612.45943
pdf_url: https://arxiv.org/pdf/2612.45943
published: '2026-12-28'
collected: '2026-12-30'
category: LLM
direction: LLM 原生记忆架构
tags:
- Memory
- Native Memory
- LLM
- Autonomous Management
- Hybrid Representation
- Reasoning
one_liner: 混合潜在记忆与原文检索的原生记忆架构，实现自主记忆管理与加速解码
practical_value: '- 混合记忆表示可借鉴：用少量特殊 token 的 hidden states 压缩长期用户画像或行为序列，同时保留原始交互日志作为可检索原文，在推荐重排、对话式推荐等场景中减少
  context 长度并兼顾精度。

  - 自主记忆管理思路：通过微调让模型自行决定何时存储、召回、检索，替代预设规则，可用于电商导购 Agent 或客服机器人的动态上下文管理，避免人工设计记忆策略。

  - 训练流程可复用：三阶段 SFT（先学编码潜在记忆，再学管理操作，再学检索） + RL 优化策略，适合需要教会模型使用新记忆 token 或工具调用的场景；有训练能力的团队可以尝试。

  - 原生化记忆索引无需额外向量库，可降低线上检索链路复杂度，但需要额外 SFT 成本，适合对延迟敏感且数据充足的长会话任务。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：LLM 在长期交互和长 horizon agent 任务中需要高效可靠的记忆机制。现有 native memory 架构常因潜在压缩导致信息损失，且预设记忆管理策略适应性有限。

方法：MemGist 采用混合记忆表示——选定记忆 token 的 contextualized hidden states 作为紧凑工作表示，并充当原生索引检索配对的逐字文本，平衡效率与信息保真度。通过专用记忆 token，模型自主决定保留什么、何时召回潜在记忆、何时检索原文细节。训练分三阶段 SFT：先学习编码和利用潜在记忆，再学习自主管理存储与召回，最后学习在需要时检索原文；随后用 RL 进一步优化记忆管理策略。

关键结果：在多个 benchmark 上优于其他 native memory 架构；128K token 历史下，相比 full KV cache 解码加速 3.66 倍；分析显示具备强上下文召回能力。

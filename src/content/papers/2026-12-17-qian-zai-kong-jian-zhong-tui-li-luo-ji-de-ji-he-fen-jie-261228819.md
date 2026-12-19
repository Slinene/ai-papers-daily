---
title: Geometric Decomposition of Reasoning Logic in Latent Spaces
title_zh: 潜在空间中推理逻辑的几何分解
authors:
- Ziwen Zhao
- Haowei He
- Shuangyong Song
- Menglin Yang
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
- Xingchen AGI Lab, China Telecom
arxiv_id: '2612.28819'
url: https://arxiv.org/abs/2612.28819
pdf_url: https://arxiv.org/pdf/2612.28819
published: '2026-12-17'
collected: '2026-12-19'
category: Reasoning
direction: 潜在 CoT 推理几何分解与训练目标
tags:
- Latent CoT
- Geometric Decomposition
- SVD
- LLM Reasoning
- Distillation
- Orthogonal Subspace
one_liner: 用 compact SVD 分解潜在推理链，提出几何正则化目标缓解中间状态坍缩，提升数学推理 12.7%–35.5%
practical_value: '- 在构建需要多步推理的 LLM Agent（如购物推荐、营销策略生成）时，可尝试用 latent CoT 替代显式 CoT，降低
  token 消耗和延迟；若采用 outcome reward 训练，需警惕中间状态坍缩，可借鉴本文几何正则化：对 latent 状态做 SVD，对齐主方向并扩展开正交子空间，保持推理路径多样性。

  - 蒸馏小模型做隐式推理时，参考辅助目标设计：不仅对齐最终答案，还要对齐推理链的 principal direction，提升小模型对核心逻辑的捕获能力；正交扩展则防止过拟合单一出口。

  - 分析 LLM 推理质量时，可用 compact SVD 诊断 latent 轨迹的条件数或坍缩程度，作为离线评估指标，类似检测 embedding 退化。

  - 该工作聚焦数学推理，但几何分解思想可用于任何顺序 latent 状态表示（如用户行为序列的语义轨迹）去理解逻辑结构。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**
潜在 CoT 推理将语言 CoT 压缩为固定长度连续潜在状态，减少 token 开销，但多数方法仅用 outcome reward 监督是否到达答案状态，缺乏对推理空间本身的指导。

**方法关键点**
基于 compact SVD 对 latent reasoning chain 做几何分解，分离 principal direction（主方向）与 orthogonal subspace（正交子空间）。实证发现：主方向关联核心逻辑形式，正交子空间关联语义转换逻辑。提出基于几何分解的辅助目标用于蒸馏式潜在推理：将 latent chain 对齐到语言 CoT 的主方向，同时均匀扩展正交子空间。理论分析显示 outcome-rewarding 会导致中间状态向“理想出口”收敛，形成 ill-conditioned reasoning；辅助目标缓解收敛、扩展正交子空间，为答案解码提供更丰富信息。

**结果**
在 Llama 3 和 Qwen 3 上，困难数学推理设置下平均 Pass@1 相对提升 12.7%–35.5%，验证有效性与几何可解释性。

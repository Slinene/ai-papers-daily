---
title: AMScale-D Technical Report
title_zh: 广告推荐系统的模型缩放与多教师知识蒸馏框架 AMScale-D
authors:
- Jiahua Luo
- Liangbo Ning
- Jushuo Chen
- Shuo Yang
- Lingyu Wu
- Feng Zhang
- Bo Fu
- Anduin Jiang
- Shijie Quan
- Yafei Wang
affiliations:
- Tencent
arxiv_id: '2612.41739'
url: https://arxiv.org/abs/2612.41739
pdf_url: https://arxiv.org/pdf/2612.41739
published: '2026-12-25'
collected: '2026-12-29'
category: RecSys
direction: 工业级广告推荐模型缩放与蒸馏
tags:
- Knowledge Distillation
- Scaling Laws
- Multi-Teacher
- pCVR
- Industrial RecSys
one_liner: 三类互补教师与多教师去偏蒸馏，将大模型能力高效迁移至在线轻量模型，五场景 GMV 提升 0.6%-4.3%
practical_value: '- **解耦蒸馏 + 离线缓存**：教师 logits 和量化隐藏状态预计算并持久化，学生训练无需重复教师推理，适合大规模多学生部署；存储压缩和外部存储系统可参考。

  - **辅助塔隔离**：为每个教师建独立 auxiliary tower，蒸馏损失只更新 aux tower 和共享 backbone，serving tower
  仅由真实标签监督，避免教师偏差直接污染线上预测头，这是在线安全蒸馏的关键 trick。

  - **多教师去偏校准与门控融合**：每个教师用轻量 MLP 将 logits 校准到目标场景分布，再按任务门控融合多教师信号，能有效抑制跨场景教师的预测偏差（如长尾任务偏差
  +66% 降到接近 0）；适合电商多域多任务蒸馏场景。

  - **隐藏状态蒸馏**：量化教师隐藏表示 + 样本级路由专家（池化/交叉注意力混合）匹配，比仅 logits 蒸馏迁移率提升近一倍；可作为增强知识迁移效率的有效手段，尤其当教师与学生架构不完全对齐时。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
工业广告推荐在线服务受严格推理延迟与成本约束，模型参数预算有限，无法直接部署大模型。受 LLM 缩放律启发，论文探索能否通过模型缩放解锁更强推荐能力，并借助知识蒸馏将能力迁移至轻量在线模型。现有知识蒸馏多为单教师输出层监督，未充分挖掘多教师互补、偏差校准与隐藏表示迁移的潜力。

**方法关键点**
- **三类教师构建**：
  - In-Domain Teacher (I)：同场景同架构，仅放大参数/数据/特征。验证推荐模型 scaling laws：token 维度 64→224 带来 +0.32pp AUC；1.07B 参数教师相对 10M baseline 提升 +0.52pp；数据量 3.24B→10.80B 提升 +0.38pp；特征数 1K→3K 提升 +0.35pp。
  - Streaming LFM Teacher (R)：跨场景流式训练，引入 Multi-Scenario Multi-Task Distribution Learning (MMDL) 模块，用场景/任务 token 对特征表示做 cross-attention，缓解标签稀疏。Hybrid MMDL（层级+后置）提升 +0.16pp AUC。
  - Stationary LFM Teacher (S)：全局打乱两年历史数据、多 epoch 训练、去除细粒度 ID 特征、月更新，增强长期偏好建模。停止更新后性能衰减 -0.82pp，优于在线模型的 -1.27pp。
- **蒸馏框架**：
  - 解耦蒸馏：教师 logits 和量化隐藏状态离线缓存，学生训练无需教师推理。
  - 教师特定辅助塔：每个教师一个 aux tower，serving tower 仅由真实标签监督，隔离蒸馏梯度。
  - 教师去偏模块：用 MLP 将教师 logits 校准到目标场景分布，再按任务门控融合多教师校准信号。
  - 损失改进：样本自适应 Jensen-Shannon 散度 (A-JSD) 替代固定 KL，提升蒸馏鲁棒性。
  - 隐藏状态蒸馏：量化教师隐藏表示，用样本级路由专家匹配教师表示，并加入 in-batch 对比学习。

**关键实验**
在线 A/B 测试覆盖五个腾讯广告 pCVR 场景，GMV 提升 0.6% ~ 4.3%。蒸馏迁移率从 37% 提升到 73%，学生 AUC 增益从 0.344pp 提升至 0.745pp。离线 WeChat Moments 四个转化任务上，全框架平均 AUC lift 达 0.3404pp。

**最值得记住的一句话**：多教师去偏蒸馏 + 辅助塔隔离 + 隐藏状态蒸馏，能将大模型缩放带来的收益高效、安全地迁移至在线轻量模型，且不污染线上预测头。

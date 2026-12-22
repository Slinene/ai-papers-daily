---
title: 'UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders'
title_zh: UniMixer-V2：推荐系统中特征交互与序列建模的协同缩放
authors:
- Mingming Ha
- Jianxi Feng
- Linxun Chen
- Lei Liang
- Guanchen Wang
- Zhaojie Liu
- BaoLin Ye
- Xiao Liang
- Yanan Niu
- Han Li
affiliations:
- Kuaishou Technology, Beijing, China
arxiv_id: '2612.34300'
url: https://arxiv.org/abs/2612.34300
pdf_url: https://arxiv.org/pdf/2612.34300
published: '2026-12-21'
collected: '2026-12-22'
category: RecSys
direction: 特征交互与序列建模联合缩放
tags:
- UniMixer-V2
- Feature Interaction
- Sequence Modeling
- DAHM
- Scaling Laws
- Industrial RecSys
one_liner: 提出统一框架协同缩放特征交互与序列建模，通过 DAHM 实现全局逐元素混合，用户侧解耦提升 QPS 45%
practical_value: '- DAHM 替代多头注意力做特征交互：在排序模型里，用列归一化的可学习全局混合矩阵 + 局部投影，避免复杂 Sinkhorn
  训练，同时实现全局逐元素混合；可直接替换现有多头自注意力，节省 FLOPs。

  - MixCross 等价变换：将含原始序列的联合交互矩阵拆成 `W_global H + A S` 两项，避免 `[T, T+L]` 中间张量导致的 OOM；长行为序列建模时可复用这个
  trick。

  - 用户侧计算解耦共享：把用户 token 与序列计算从物品侧解耦，多目标/多候选请求内只算一次用户侧，QPS 提升 45%；在电商多预估目标、广告多创意排序场景可直接落地。

  - 归一化策略：参数矩阵列向 BallNorm + 隐藏状态 ℓ2 归一化，代替稠密约束和退火，训练更稳定，对深模型缩放有帮助；推荐排序模型扩层时优先加深度而非宽度，收益更明显。'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
工业推荐排序模型需要融合用户、物品、上下文与历史行为。特征交互与序列建模长期独立发展，无法联合优化：特征交互模块感知不到序列建模过程，序列建模提取的表示可能与下游特征交互不对齐，导致行为信息未被充分利用。随着模型容量与行为序列长度增长，在有限推理预算下协同缩放这两类能力成为关键挑战。

**方法关键点**
- **nUniMixer 框架**：提出 DAHM（Dual-Axis Heterogeneous Mixer），通过转置全局混合矩阵实现全局逐元素特征混合，突破原 UniMixer 局部+全局的限制；用列向 BallNorm 归一化参数矩阵和 ℓ2 归一化隐藏状态，放宽 doubly stochastic/稀疏约束，去掉 Sinkhorn 和温度退火，简化训练。
- **nUniMixer-Seq**：将原始多行为序列注入每个 block，提出 MixCross 模块在同一单元内联合优化序列建模和特征交互；使用全局混合矩阵作用于隐藏状态，同时用交叉注意力从原始序列聚合信息，并通过等价变换避免 `[T, T+L]` 大矩阵乘法，防止 OOM。
- **UI-nUniMixer-Seq**：用户-物品解耦设计，用户侧 token 和序列计算在请求内多目标/多候选共享，仅物品侧单独计算，显著降低推理成本，在线 QPS 提升 45%。

**关键实验**
- 四个公共数据集（QK-Video、KuaiRand、TAAC-25、MerRec）共 17 个任务，nUniMixer/nUniMixer-Seq 在 13 个任务 AUC 最高；nUniMixer-Seq 平均 FLOPs 仅 53.44 GFLOPs/batch，远低于 MixFormer 的 908.44。
- 快手广告投放：nUniMixer-4-Blocks 用户留存 AUC +0.9622%，在线 A/B CAD +4.775%，且无需额外 GPU。
- 快手推送通知：nUniMixer-Seq 较 TokenMixer-Large CTR AUC +0.061%（主端）/ +0.129%（Lite），在线 DAU +0.063%，推理资源仅增加 9%。

**最值得记住的一句话**
归一化 + 全局逐元素混合 + 用户侧解耦，是用低计算成本实现特征交互与序列建模协同缩放、并成功上线工业推荐系统的一套可复用模板。

---
title: 'ModuleFit: Preserving Module Composition in Model Merge'
title_zh: ModuleFit：保留模块组合的逐层模型合并方法
authors:
- Ziheng Peng
- Yan Hong
- Jun Lan
- Huijia Zhu
- Weiqiang Wang
- Xiting Wang
affiliations:
- Ant Group
- Renmin University of China
arxiv_id: '2612.44671'
url: https://arxiv.org/abs/2612.44671
pdf_url: https://arxiv.org/pdf/2612.44671
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: 模型合并 · 逐层模块拟合
tags:
- model merging
- layer-wise fitting
- token-balanced regression
- multimodal LLM
- expert fusion
one_liner: 以线性→组件→块三级逐层拟合实现多专家合并，六专家接近路由水平且保留基座通用能力
practical_value: '- 多领域 LLM 服务降本：电商/搜索/推荐常需维护多个领域专家模型，可用 ModuleFit 将各领域专家合并为单一模型，仅需每专家几百条无标注
  prompt，省去多模型部署或多教师蒸馏成本。

  - 多模态 token 不平衡处理可迁移：线性拟合阶段采用 token 类别等权 + 目标范数归一化，避免图像 token 淹没文本 token；在商品图文描述、短视频理解等多模态任务中，可借鉴该加权方式提升回归稳定性。

  - Gram 矩阵收缩与死通道保护：线性闭式解中收缩 Gram 非对角项（α=0.3）并屏蔽近乎静默的输入通道，防止低方差方向过拟合；该 trick 可用于 LoRA
  合并、适配器融合等场景。

  - 三粒度级联初始化：从线性闭式解到组件再到整块，逐级避免病态优化；在需要合并多个 LoRA/专家模块时，可先做闭式线性拟合作为初始化，再小步微调组件，比直接整块优化更稳。'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

**动机**
模型合并旨在把多个微调专家融合为单一模型，避免多模型部署或联合重训。但现有合并方法仍明显落后于训练式集成（如 multi-teacher on-policy distillation, MOPD）。实验发现，单看每个线性投影，重置回基座权重对专家分数影响很小（≤2.6 分），但整组重置（如整个 FFN 或注意力+FFN）会造成 8.6~25.5 分的大幅下降，说明层内模块间组合关系比独立投影更重要。仅匹配单个线性映射无法保证组合正确，而直接拟合整块在小样本校准数据下条件病态。

**方法关键点**
- **三级逐层拟合**：对每个 decoder 层依次进行①线性投影闭式拟合（改进 RegMean，token 类别均衡加权 + Gram 收缩 + 死通道保护）；②组件级拟合注意力，再拟合 FFN，使用相对目标函数；③整块微调，联合优化注意力与 FFN 参数，以对齐专家层的残差输出。
- **共享目标**：跨专家、跨 prompt 等权，token 类别（图像/文本/特殊）等权，且按专家目标范数归一化，防止图像 token 主导。
- **仅需少量无标注 prompt**：每专家采样 256 条，总计 1536 条；层序前向传播，使每层看到合并后输入，纠正上游漂移。

**关键实验**
在开源 MergeBench-VL 上，基于 Qwen3.5-9B 和 Gemma-4-12B-IT 各训练六个领域专家（Grounding, Chart, VQA, OCR, GUI, Embodied），共 18 个专家基准 + 7 个通用基准，对比 13 种合并方法。Qwen 基座上 ModuleFit 专家平均 80.61，达到路由专家上限的 98.9%，通用平均 69.44，保留基座 96.9%，专家平均领先最强基线 2.64 分，且通用平均最高。Gemma 基座上同样取得最佳专家平均。消融显示去掉任一阶段都会损失性能，闭式线性初始化对后续阶段有正则化作用。

**最值得记住的一句话**：多专家合并的核心不是拟合单个权重矩阵，而是逐层保留模块间的组合关系——线性闭式解提供良好初始化，组件级与块级拟合逐步修正非线性耦合。

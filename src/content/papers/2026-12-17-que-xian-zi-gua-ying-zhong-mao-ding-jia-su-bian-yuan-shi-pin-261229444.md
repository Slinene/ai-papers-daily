---
title: Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring
title_zh: 缺陷自适应重锚定加速边缘视频世界模型
authors:
- Umair Nawaz
- Ufaq Khan
- Abdelrahman M. Shaker
- Muhammad Haris Khan
- Salman Khan
- Fahad Shahbaz Khan
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence
- Linköping University
arxiv_id: '2612.29444'
url: https://arxiv.org/abs/2612.29444
pdf_url: https://arxiv.org/pdf/2612.29444
published: '2026-12-17'
collected: '2026-12-20'
category: Other
direction: 视频世界模型边缘推理缓存与重锚定控制
tags:
- World Model
- Edge Inference
- Training-free
- Caching
- Video Generation
- Efficiency
one_liner: DARC 训练无关地将每次新评估同时作为锚点和误差反馈，通过预测不可靠时重锚定实现视频世界模型加速与节能
practical_value: '- 对昂贵模型调用的缓存策略可借鉴「误差校准 + 重锚定」思路：不要固定缓存命中，而是监控预测误差信号，当累积误差暴露不可靠时强制重新计算，适合生成式推荐中
  LLM 推理或 Semantic ID 解码的重复路径优化。

  - 利用已有评估做双重用途（anchor + feedback）是低成本技巧：在 Agent 多步推理或 RAG 生成中，可把每次 LLM 输出既当作后续步骤的预测参考，又用来校准对跳过步骤的误差估计，无需额外训练。

  - 路由信号与真实误差的高相关（Spearman ρ 0.95）说明：如果要做推理跳过，关键是设计能追踪自身误差的路由信号，而不是简单复用相似度或步长启发式；这可用于电商场景中生成式推荐模型的动态
  early exit 或 token 缓存决策。

  - 边缘部署优先关注能效：DARC 在端侧 Jetson 上 59-70% 能耗下降，对需要低延迟低功耗的业务（如端侧商品文案/搜索建议生成）有参考价值，采用训练-free
  方案可避免额外部署成本。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

**动机**：视频世界模型采样需要大量昂贵神经评估。缓存能跳过部分评估，但每次近似输出会改变后续轨迹，且误差恰恰在跳过时不可观测，导致缓存策略难以保证质量。

**方法关键点**：DARC 是训练无关方法，将每次真实评估同时用作两个用途：一是作为锚点预测完整模型输出，二是作为反馈校准它替换掉的预测误差。它利用近期锚点的 latent-state 和 timestep 几何做预测，从调用前的预测误差中校准预测器。当累积暴露表明进一步预测不可靠时触发重锚定。DARC 在跳过步骤不增加任何神经评估，且不改动原生采样 schedule 和 solver。其路由信号与自身重用误差的 Spearman 相关系数达 0.95，远高于此前缓存方法。

**关键结果**：在四种世界模型家族、七个基准上，DARC 在每个家族上都比此前缓存更快更节能。端侧 Jetson AGX Thor 上达到 2.4-3.0× 端到端加速，能耗降低 59-70%；跨五种 GPU 平台最高 3.8× 加速，质量接近未加速参考。当所有缓存调到相同速度时，DARC 在所有七个基准上最接近原模型。

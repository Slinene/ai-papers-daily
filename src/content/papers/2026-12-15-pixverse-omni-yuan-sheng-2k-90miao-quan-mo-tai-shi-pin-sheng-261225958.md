---
title: 'Beyond Trial and Error: A Paradigm Shift toward Reliable Omni-Modal Video
  Generation'
title_zh: PixVerse-Omni：原生2K 90秒全模态视频生成与稀疏推理优化
authors:
- Lionel Deng
- Muyuan Lin
- Jason Chen
- Muyao Chen
- Xiran Chen
- Yinuo Chen
- Jingyi Chi
- Xinyue Deng
- Yuanshu Hu
- Henry Huang
arxiv_id: '2612.25958'
url: https://arxiv.org/abs/2612.25958
pdf_url: https://arxiv.org/pdf/2612.25958
published: '2026-12-15'
collected: '2026-12-17'
category: Other
direction: 全模态视频生成模型与推理优化
tags:
- Omni-Modal Video Generation
- Sparse Attention
- Mixture of Experts
- Inference Optimization
- Long-form Video
- Multimodal
one_liner: 首个单骨干原生生成2K 90秒视频的统一全模态模型，通过99%稀疏注意力与MoE将推理成本降低约60%。
practical_value: '- 电商商品视频生成：利用PixVerse-Omni支持最多30张图像、5段视频、5段音频作为参考并保持角色/产品一致性，可构建商品多角度图生视频流水线，自动生成商品展示或广告短片；其统一骨干免去文本/图像/多模态任务路由，减少多模型切换工程复杂度。

  - 长序列建模：Flow-Adaptive Sparse Attention在超百万token时空上下文上以最高99%稀疏度保留局部细节与全局一致性，对推荐系统中用户长行为序列、多模态feed流建模有参考价值，可尝试类似“流自适应”稀疏策略替代固定窗口或全局稠密注意力。

  - MoE推理降本：硬件原生稀疏kernel、统计校准NVFP4专家执行、重叠序列并行整体降低约60% serving成本，这套协同设计与量化/稀疏化思路可直接迁移到大模型推荐或Agent推理服务的MoE层优化。

  - 生成质量评测：V-Pitfalls从物理合理性与因果事件推进评估视频生成，启示广告创意AIGC质量评测需补充物理一致性与时序因果维度，而非只看图像相似度或文本匹配。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：现有视频生成依赖反复试错，难以可靠生成长时、多模态一致的视频内容，且多任务依赖多个专家模型路由。

**方法关键点**：
- PixVerse-Omni采用单骨干统一支持文本、图像、多模态参考的生成与编辑；OmniCore计算引擎处理超百万token时空上下文。
- Flow-Adaptive Sparse Attention动态控制token间信息交换，与Pix-MoE按视觉token选择专家配合，双分支结构在最高99%视频注意力稀疏度下保留局部细节与全局连贯性。
- 渐进多模态训练提升组合控制、感知保真与偏好对齐；推理栈集成硬件原生稀疏kernel、统计校准NVFP4专家执行、重叠序列并行，相对全精度基线降低约60% serving计算成本。

**关键结果**：
- 支持40镜头叙事、亚秒级时序控制，可接受30张图像、5段视频、5段音频作为参考。
- 在2026年12月15日Artificial Analysis榜单文生视频双轨排名第一，V-Pitfalls六个维度全部第一，RBench综合分数最高。

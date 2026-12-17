---
title: 'RH-H3 Infinite: Real-Time and Long-Horizon Audiovisual Generation with a 33B
  Diffusion Transformer'
title_zh: RH-H3 Infinite：33B 扩散Transformer在消费级PCIe GPU上实现实时长时音视频生成
authors:
- Haonan Li
- Linxin Guo
- Hongyuan Liang
- Haojie Ren
- Yu Tang
- Simeng Tao
- Jian Wen
- Hao Yang
- Xiaoya Yang
- Dehai Yu
affiliations:
- RunningHub AI Research Team
- haimacloud
arxiv_id: '2612.24571'
url: https://arxiv.org/abs/2612.24571
pdf_url: https://arxiv.org/pdf/2612.24571
published: '2026-12-15'
collected: '2026-12-17'
category: Multimodal
direction: 实时长时音视频生成与推理优化
tags:
- Audiovisual Generation
- Diffusion Transformer
- Real-time Inference
- Distillation
- Sparse Scheduling
- Model Compression
one_liner: 在8卡RTX 5090上以0.99实时因子完成10分钟音视频生成，通过蒸馏、稀疏调度和压缩大幅降低延迟
practical_value: '- 若在推荐系统中使用扩散模型生成内容（如商品短视频、广告创意），可借鉴4-NFE自强制蒸馏，将推理步数压至4步以内，同时配合固定窗口曝光自身预测，在可接受质量损失下大幅降低延迟。

  - 多GPU推理通信调度：文中用单个稀疏mask同时调度PCIe传输和CUDA kernel refill，并压缩请求字节66.81%，对大规模推荐模型的多卡推理（尤其是无NVLink的消费级硬件）有直接工程参考价值，可减少通信瓶颈。

  - 自适应预算分配（9+3图像/视频步数）在全负载时减半去噪时间，类似推荐系统中根据实时负载动态调整精排深度或候选集大小，平衡延迟与效果。

  - 实时生成代理（CinemaDirector + live agent）控制剪辑和响应时机，可用于电商直播场景下的实时内容生成与导播自动化，但核心仍是工程优化，业务算法层面的借鉴有限。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

**动机**：33B扩散Transformer生成音视频成本高、延迟大，难以在无NVLink的消费级GPU上实现实时、长时续生成。

**方法关键点**：
- 固定窗口自回归暴露：每步工作受限，模型反复消费自身预测，维持长时一致性。
- 4-NFE自强制蒸馏：将扩散推理步数降至4步，并融合旋转与NVFP4-RHT16 packing。
- 单一稀疏mask统一调度PCIe传输与CUDA kernel refill，压缩每GPU pair请求字节66.81%，语音期间稀疏层。
- 修正机制降低新latent协方差距离16.7%，改善长时累积误差。
- Curve-AdaLN使调制存储减少335倍，支持两遍渲染；自适应9+3图像/视频预算在满负载下将去噪时间减半。

**关键结果**：在8块RTX 5090上两个run分别生成600.167秒音视频，耗时596.061/596.697秒，实时因子0.9932/0.9942；解码窗口平均间隔从4.275s降至4.216s，低于4.25s播放预算；SenseNova-Realita因果模型在4卡达25.68fps含解码。

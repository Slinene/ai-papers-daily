---
title: 'FasterOmni: Training-Free Codec-Aware and Pipeline-Accelerated Inference for
  Omnimodal Video Reasoning'
title_zh: FasterOmni：训练无关的码流感知与流水线加速全模态视频推理
authors:
- Haodong Zhang
- Rui Xu
affiliations:
- College of Information Science and Technology, Jinan University, Guangzhou, China
arxiv_id: '2612.46762'
url: https://arxiv.org/abs/2612.46762
pdf_url: https://arxiv.org/pdf/2612.46762
published: '2026-12-29'
collected: '2027-01-02'
category: Multimodal
direction: 全模态视频推理 · 推理加速
tags:
- Omnimodal
- Video Reasoning
- Inference Acceleration
- Training-Free
- I-frame Sampling
- Visual Token Pruning
one_liner: 训练无关系统在压缩GOP域直接采样I帧并剪枝视觉token，实现3.32倍端到端加速和18.2%显存下降
practical_value: '- 多模态商品视频/直播理解场景中，可利用视频编码的 GOP 结构直接采样 I 帧代替均匀帧采样，减少解码和视觉 token 数量，降低延迟与显存，无需训练。

  - 多轮视频问答/Agent 交互中，跨查询缓存视觉和音频特征（EncoderCache）可大幅加速 follow-up queries，对商品视频多次提问（如“材质？”“适合什么场景？”）特别有效。

  - 采用 KL 校准的视觉 token 剪枝（如 layer-19 VTW19），在保持精度前提下动态移除冗余视觉 token，可迁移到商品图像/短视频的多模态
  embedding 生成，降低后续 LLM 输入长度。

  - 异步 CPU 预取（PrefetchRingBuffer）和 prepared-input 复用可掩盖数据准备开销，对实时推荐场景下多模态候选生成有借鉴意义。'
score: 6
source: arxiv-cs.MM
depth: abstract
---

动机：全模态 LLM（7B-9B）在单卡工作站/边缘服务器上推理长视频成本高：32帧 Qwen2.5-Omni-7B 产生约11520视觉token，占用30.05GiB显存，59.9%时间花在主机解码与准备。现有 token pruner 仍需解码编码所有帧，per-query selector 增加额外开销且阻碍跨查询复用。

方法关键点：双阈值 I-frame 供应门（N_min=4, N_floor=24）检查关键帧计数，稀缺时回退 P/B 帧采样并保持保留下限；查询无关的均匀 I-frame 采样达到 minimax 最优时间覆盖；门控 seek-first 解码与 KL 校准视觉 token 撤回（Qwen 的 layer-19 VTW19）；结合 prepared-input 复用、异步 CPU 预取（PrefetchRingBuffer）、跨查询特征缓存（EncoderCache）。

结果：在 Video-MME、NExT-QA、MVBench 共 1322 问题上，FasterOmni-Full 相对 32帧 Qwen 端到端加速 3.32×（follow-up 查询 5.64×，每查询 1.01s），per-query FasterOmni-Core 1.52×；GPU 执行加速 1.95×，峰值显存降低 18.2%（30.05 至 24.58GiB），精度 76.85% vs 78.21%（p=0.063），Core 与 Full 输出完全一致。零样本迁移到 MiniCPM-o 4.5 得 2.16× 加速，精度 77.00% vs 77.76%（p=0.295）。

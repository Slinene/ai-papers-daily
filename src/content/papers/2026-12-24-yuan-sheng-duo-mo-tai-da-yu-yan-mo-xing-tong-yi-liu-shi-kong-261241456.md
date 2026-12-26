---
title: One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction
title_zh: 原生多模态大语言模型统一流式空间推理与三维重建
authors:
- Yiran Guan
- Cheng Wang
- Yuhan Liu
- Pei Fu
- Zhenbo Luo
- Jian Luan
- Dingkang Liang
- Xiang Bai
affiliations:
- Huazhong University of Science and Technology
- SeerRay-Lab, Xiaomi
arxiv_id: '2612.41456'
url: https://arxiv.org/abs/2612.41456
pdf_url: https://arxiv.org/pdf/2612.41456
published: '2026-12-24'
collected: '2026-12-26'
category: Multimodal
direction: 流式空间推理与三维重建统一
tags:
- MLLM
- Spatial Reasoning
- 3D Reconstruction
- Streaming Video
- Depth Prediction
- Camera Pose
one_liner: 单一MLLM在流式视频上直接输出深度、相机位姿并回答空间问题，无需外部几何模块
practical_value: '- 对 Agent/对话式推荐：借鉴预测头直接接 LLM 隐藏态的架构，让同一模型同时输出 item 表示、推荐理由或下一步动作，省掉外部适配模块；适合需要多路输出（排序分+解释+对话状态）的场景。

  - 对实时用户行为/短视频流建模：StreamLink 的早期时序融合思路可迁移，在特征编码器层而非顶层做跨帧/跨事件关联，能更早捕捉用户行为序列依赖，降低 token
  数并提升在线推理速度。

  - 对响应时机/触发式推送：模型自学习何时回答或 standby 的机制，可用于电商 Agent 决定何时向用户发起推荐或询问，避免过早打扰；可通过少量时机监督或策略梯度实现。

  - 多任务几何监督提升主任务：显式加入辅助回归头（如行为标签预测、停留时长预测）并共享 LLM 表示，可能增强模型对空间/序列关系的理解；但需谨慎验证辅助任务与主任务的相关性，避免负迁移。'
score: 6
source: arxiv-cs.CV
depth: abstract
---

3D 重建模型只恢复几何而缺乏推理，MLLM 要么不输出几何、要么依赖独立 3D 模块。Uspace 通过一个原生 MLLM 统一流式空间推理与重建：在单次因果处理视频流时，预测头直接从 MLLM 隐状态解码逐帧稠密深度与相机位姿，同一隐状态同时用于回答空间问题和判断何时响应，无需外部几何模块。

为使视觉编码器具备跨帧对应能力，引入 StreamLink，在 ViT 早期加入时序建模，将每帧与历史帧连接后再送入 LLM。训练数据混合几何与空间指令，发现几何监督反向提升空间推理。

实验中 Uspace-4B 在 Co3Dv2 位姿精度匹配流式重建模型 CUT3R，KITTI 视频深度超越 CUT3R；在空间 VQA 基准 VSI-Bench 达 74.2，为对比 MLLM 中最优；在 Stream3D-Bench 回答时机准确率 96.1%，单 GPU 每帧约 33 ms。结果表明 3D 重建与空间推理可由同一个简单 MLLM 承担。

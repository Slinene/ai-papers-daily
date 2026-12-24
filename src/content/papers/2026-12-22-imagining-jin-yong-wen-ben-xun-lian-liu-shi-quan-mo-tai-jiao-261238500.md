---
title: 'Imagining: Text-Only Training for Streaming Omni-Modal Interaction'
title_zh: Imagining：仅用文本训练流式全模态交互模型
authors:
- Haolin He
- Zheqi Dai
- Yuan Feng
- Kexin Huang
- Yudi Shi
- Qi Chen
- Dongchao Yang
- Ziyue Jiang
- Qize Yang
- Hangrui Hu
affiliations:
- The Chinese University of Hong Kong
- Alibaba Token Hub
- Fudan University
- Shanghai Jiao Tong University
arxiv_id: '2612.38500'
url: https://arxiv.org/abs/2612.38500
pdf_url: https://arxiv.org/pdf/2612.38500
published: '2026-12-22'
collected: '2026-12-24'
category: Multimodal
direction: 多模态流式交互 · 纯文本训练
tags:
- Streaming Interaction
- Omni-modal
- Text-only Training
- Qwen3-Omni
- Proactive Response
- Multimodal
one_liner: 用纯文本对话让模型想象多模态流，将 turn-based Qwen3-Omni 微调为流式交互模型并超越四个开源基线
practical_value: '- 用纯文本构造 chunk 级流式对话，标注 silence/reply，可以零成本训练模型学会“何时回复、何时沉默”；电商直播或客服
  Agent 可借此模拟用户行为流，训练主动插话或推送时机，不需要真实音视频流数据。

  - 只微调语言组件、冻结视觉/音频编码器，显著降低训练和部署成本；在已有 LLM 上仅需文本数据即可增加流式交互能力，适合快速迭代业务 Agent。

  - 将“是否响应”建模为序列决策问题，可迁移到在线推荐/消息推送：把用户行为序列切块，模型在每块后决定是否推送推荐文案或保持沉默，改善推送时机和用户体验。

  - 推理时移除想象指令，由真实编码器处理多模态流，说明文本模拟训练与真实多模态推理可以解耦；业务落地时可先用文本模拟训练，再用少量真实流做适配，减少数据采集成本。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：流式全模态交互模型（SOIM）需逐块处理音频、视频或文本，并在每块后决定回复还是沉默。学习长时间沉默和主动响应需要大量多样、精确标注的流式数据，例如用户可能在答案出现前很久就提问，单个查询也可能触发多次回复；真实视频/音视频交互记录难以获取。

**方法关键**：提出 Imagining，一种纯文本训练方法。训练时，模型被要求从连续的文本描述块中“想象”多模态流，每个文本块配对目标回复或 silence marker；推理时移除该指令，由原始视觉/音频编码器处理真实流。将 turn-based 的 Qwen3-Omni 仅微调其语言组件，使用 36,000 个纯文本对话完成训练。

**关键结果**：在 OVBench、StreamingBench、ProactiveVideoQA、OmniPro、OVO-Bench、ODV-Bench 六个 benchmark 上，模型在五项上超过四个开源 SOIM 基线（MiniCPM-o 4.5、Gander、Realtime-Venus-Omni、Sage-Interaction）；六项得分分别为 51.57/71.16/36.11/22.69/69.16/57.14。

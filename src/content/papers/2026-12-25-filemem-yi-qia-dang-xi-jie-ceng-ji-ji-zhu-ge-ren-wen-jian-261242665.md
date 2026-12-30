---
title: 'FileMem: Remembering Personal Files at the Right Level of Detail'
title_zh: FileMem：以恰当细节层级记住个人文件
authors:
- Hoang-Nhat Nguyen
- Nguyen Bao Anh
- Chen Change Loy
affiliations:
- S-Lab, Nanyang Technological University
- Hanoi University of Science
- Synvo AI
arxiv_id: '2612.42665'
url: https://arxiv.org/abs/2612.42665
pdf_url: https://arxiv.org/pdf/2612.42665
published: '2026-12-25'
collected: '2026-12-30'
category: RAG
direction: 多保真度记忆系统，优化文件检索问答
tags:
- Memory
- RAG
- Multi-fidelity
- File retrieval
- Unsupported claim
one_liner: 多保真度记忆系统解决文件助手中检索表示与问答所需细节不匹配的问题
practical_value: '- **多保真度索引**：对商品/内容构建不同粒度的表示（如标题、摘要、结构化属性、原始片段），检索时先取粗粒度，再按需回源，避免重复处理原始图片/视频，适合电商多媒体商品信息。

  - **按 claim 类型选择证据**：在问答或推荐解释中，先判断问题需要哪类信息（如规格 vs. 外观），只取对应层级的观察，减少无关 token 消耗，提升
  LLM 响应速度。

  - **成本预算下按需回源并缓存**：设定每次查询的回源预算，不足时只检查相关源区域，并将新提取的观察存入记忆供后续复用，可降低多轮对话中的重复感知延迟（论文报告
  wall time 降低 26.7%）。

  - **用 unsupported claim rate 评估记忆质量**：监控模型给出的无依据结论比例，作为记忆系统是否缺失关键细节的指标，倒逼补充存储信息。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：个人文件助手需要跨文档、图像、音频、视频查找证据。可复用表示能减少重复处理，但检索友好的粗粒度表示可能遗漏问答所需细节，导致“细节层级缺口”。

**方法**：FileMem 存储多保真度的观察（observations），对每个待验证的 claim，先判断该观察是否适用于当前 claim 类型，再判断其内容是否支持该 claim。当现有观察证据不足时，在成本预算内仅检查相关源区域，并将新观察保留供后续问题复用。

**结果**：在 HippoCamp 基准上，FileMem 使用 Qwen3.8-27B 时 File F1 达 65.6，准确率 61.4%，优于所有学术基线。对比闭源 ChatGPT Desktop (GPT-5.2)，File F1 近乎翻倍（65.6 vs 35.3），准确率仅差 1.4 个百分点。相比无多保真度记忆的基线，unsupported-claim 率从 11.7% 降至 4.9%；在媒体密集型问题序列中，观察复用使查询感知 wall time 降低 26.7%。

---
title: 'CineLong: Consistent Long-Horizon Multi-Shot Audio-Visual Generation'
title_zh: CineLong：一致的长时多镜头音视频生成
authors:
- Minghong Cai
- Zhenhao Yang
- Kaixin Ding
- Xiao Fu
- Peiwen Sun
- Yilei Jiang
- Yuang Ai
- Jiadi You
- Xuyuan Xiong
- Kaiqi Liu
affiliations:
- The Chinese University of Hong Kong
- The University of Hong Kong
- Peking University
arxiv_id: '2612.48799'
url: https://arxiv.org/abs/2612.48799
pdf_url: https://arxiv.org/pdf/2612.48799
published: '2026-12-29'
collected: '2027-01-02'
category: Other
direction: 长时多镜头音视频一致性生成
tags:
- Audio-Visual Generation
- Long-Horizon Generation
- Memory Agent
- Dataset
- Error Recycling
- Consistency
one_liner: 提出全局到局部标注数据集与长短期记忆框架，提升多镜头音视频叙事一致性
practical_value: '- 全局到局部标注体系可迁移到电商商品视频/短视频创意：先识别持久实体（商品、代言人、场景），再做镜头级事件、口播文案与跨镜依赖标注，提升多镜头商品展示视频的一致性。

  - 长期/短期记忆分离架构值得借鉴：长期记忆存商品/品牌/代言人形象与声音，短期记忆存当前动作与口播，在生成多阶段广告或直播切片时，用 Goal-Driven
  Memory Agent 根据目标 prompt 检索相关历史 chunk 和关键帧，减少长序列遗忘。

  - AVER 的错误注入训练策略可迁移到 LLM Agent 长会话 memory augmentation：用模型自身生成错误样本作为记忆负例，增强推理时对不完美生成历史的鲁棒性，适合推荐系统中的生成式候选与多轮对话场景。

  - 多维度评测指标（subject/background recall、audio continuity、voice consistency、script adherence）可直接复用于电商视频生成与数字人直播的质量评估，补充传统视觉质量指标。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：长时多镜头音视频叙事需要保持角色、场景、运动与声音的跨镜头连续性，但现有数据缺乏连接全局身份与局部事件的标注，模型也缺少从不断增长且不完美的生成历史中检索有效上下文的记忆机制。

**方法关键点**：
- 构建 CineLong-709K 数据集，包含 708,794 个视频、约 20k 小时，单条序列最长 148 秒；全局到局部标注连接持久身份、局部事件、对话与跨块依赖。
- 提出 CineLong 框架：长期记忆召回角色、声音和场景，短期记忆延续当前动作和语音；推理时 Goal-Driven Memory Agent (GDMA) 根据目标 prompt 选择相关历史块及每镜头关键帧，并保留对应音频作为上下文。
- 训练时引入 Audio-Visual Error Recycling (AVER)，将模型生成的视觉和声学误差注入记忆，增强对不完美生成历史的鲁棒性。

**关键结果**：在 CineLong-Bench 上，CineLong 在 subject recall、background recall、cross-chunk audio continuity、voice consistency 和 script adherence 上均优于 MiniMax-H3、JoyAI-Echo1.5、LTX2.5 等基线，同时保持有竞争力的视觉质量。

---
title: 'Hook First, Play Real: Balancing Personalization and Gameplay Fidelity in
  Game Video Advertising'
title_zh: 钩子先行、玩法真实：平衡游戏视频广告个性化与玩法保真
authors:
- Ruoxuan Xia
- Yiyan Xu
- Xinting Hu
- Xiaoyou Zhou
- Jiayi Lyu
- Haodong Chen
- Wei Jiang
- Jiaming Zhang
- Liu Zhaojie
- Wenwu Ou
affiliations:
- University of Science and Technology of China
- Kuaishou Technology
- National University of Singapore
arxiv_id: '2612.23903'
url: https://arxiv.org/abs/2612.23903
pdf_url: https://arxiv.org/pdf/2612.23903
published: '2026-12-15'
collected: '2026-12-17'
category: MultiAgent
direction: 多智能体个性化视频广告生成
tags:
- Personalized Ad Generation
- Multi-Agent
- GRPO
- User-Conditioned Reward Model
- Game Video Advertising
- Video Generation
one_liner: 用个性化生成钩子+真实游戏画面融合多智能体与GRPO，提升游戏广告效果
practical_value: '- 混合生成范式可迁移到电商商品视频/直播引流：用个性化 story hook 抓兴趣，中后段切回真实商品展示/使用片段，避免
  AI 生成商品细节失真引发信任问题；transition 要设计为 hook 结尾动作与真实素材开头动作衔接。

  - 分组级偏好建模平衡成本与个性化：用户 embedding + HDBSCAN 聚类 + LLM 提炼 group profile，先聚类生成一批素材复用至同组人群，适合高频创意生产，避免逐用户生成成本过高。

  - 离线 reward model + GRPO 在脚本层优化，避免每次候选都渲染视频：用 14M 真实点击/有效观看日志训练 user-conditioned
  reward model，联合 CTR+EVR 奖励可防止只看点击牺牲观看质量；电商可类比预测有效观看/加购/成交的联合回报。

  - Multi-agent 分工与硬约束可复用：Planning Agent 输出结构化脚本，Hook Agent 做 generate-verify-refine，Composition
  Agent 负责音视频合成；RL 中加入 H(y) 有效性约束（完整性/时间戳/素材相关性）能防止奖励 hacking。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

动机：游戏短视频广告需要在用户兴趣匹配与游戏真实呈现之间取舍。规则剪辑保真但单一重复，直接 AI 生成视频虽多样但易出现游戏视觉/机制幻觉，误导用户并损害信任。为此提出混合范式：个性化生成 hook 开头 + 真实游戏实录中后段。

方法关键点：
- 用户分组建模：Qwen3-Embedding-0.6B 编码兴趣主题，PCA + HDBSCAN 聚成 24 个偏好组，LLM 总结 group profile，实现可规模化复用。
- 游戏素材库：MLLM 分析 gameplay 录像，挑高亮片段并生成语义描述，形成可检索 footage library。
- 多智能体流程：Planning Agent（Qwen3-VL backbone）输出结构化 ad script，包含 hook/transition/gameplay/voiceover/CTA；Hook Agent 用 Seedance 2.0 生成，GPT-5.6 Sol 做 script alignment 与 visual consistency 验证并迭代 refine；Composition Agent 用 Qwen3-TTS 做语音，FFmpeg/OpenCV 做合成。
- 反馈优化：GPT-5.6 Sol 构建 SFT 数据；部署后收集 14M 真实交互训练 User-Conditioned Reward Model (URM)，预测 click 与 effective view；GRPO 在脚本层优化 policy，奖励为两概率均值并受 H(y) 有效性约束。

关键实验：在线 10 天 A/B 中，EVR +6.740%，CTR +3.565%，游戏 DAU +1.863%，回流设备 +5.760%；离线评估个性化 8.10、游戏保真 9.10、叙事 8.40、运动平滑 0.963 均最优；URM CTR AUC 0.7728、EVR AUC 0.6939；联合奖励 GRPO 预测 CTR +31.82%、EVR +24.69%，优于单目标。

最值得记住：用个性化生成钩子+真实素材拼接，并在脚本层用真实反馈做离线 RL，可以同时提高吸引力与产品可信度。

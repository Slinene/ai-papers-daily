---
title: Preference Optimization for LLM-Native Music Recommendation
title_zh: LLM 原生音乐推荐偏好优化：稀疏奖励下的 DPO 与在线策略对比
authors:
- Yihan Wu
- Longfei Yun
- Zhuosheng Liu
- Ziyun Xu
- Fei Liu
- Xuexin Ren
- Yiting Kong
- Mingze Gao
- Guohao Xiao
- Pengfei Wang
affiliations:
- Meta Platforms, Menlo Park, CA, USA
arxiv_id: '2612.34227'
url: https://arxiv.org/abs/2612.34227
pdf_url: https://arxiv.org/pdf/2612.34227
published: '2026-12-21'
collected: '2026-12-22'
category: GenRec
direction: 生成式推荐 · Semantic ID · Post-training
tags:
- LLM4Rec
- DPO
- GRPO
- Semantic ID
- Preference Optimization
- Music Recommendation
one_liner: 在工业级稀疏奖励音乐创作推荐中，DPO 是唯一优于 SFT 的后训练方法，且训练成本低 7–16 倍
practical_value: '- 在稀疏奖励生成式推荐中，优先默认 DPO 作为 SFT 后的后训练方法，尤其当产品只消费 top-1 决策时；不要盲目上 GRPO/SDPO。上线前先测
  anchor 的 token entropy 和组内 zero reward variance 比例，若 zero variance 组占比 >50%，RL 基本无有效梯度。

  - 制造采样多样性（温度、nucleus、KL 正则）虽然能提高 unique rollout 比例，但若奖励无法区分这些候选，会直接把 exact-SID recall
  打到 0。关键是 reward-bearing diversity，不是单纯的字符串 diversity；离线诊断比调参更值得投入。

  - Semantic ID 层次结构把大部分可学信号集中在前缀 L1（genre），SFT 已捕获 coarse 信号，token-level 方法难以在更深层获得
  headroom。建议用 Hierarchical Recall 和 prefix reward 评估，而非只看 exact-match。

  - 工业落地：LoRA post-training 后合并 adapter 不影响 serving 架构；beam width 15 的 vLLM 推理是 prefill/IO-bound，sequences/s
  比 tokens/s 更有意义。训练成本 DPO 比 GRPO 低约 16 倍，适合快速迭代。'
score: 9
source: arxiv-cs.AI
depth: full_pdf
---

**动机**  
音乐创作场景（如短视频配乐）的推荐与被动收听不同：用户选歌是为了创作内容，行为信号极其稀疏，且大量冷启动用户。传统 ranking 和标准 LLM4Rec 都难以获得可靠学习信号。因此需要系统比较 SFT 之后的后训练方法（DPO、GRPO、SDPO），找出适合稀疏奖励、冷启动场景的 recipe。

**方法关键点**  
- 用 Llama-3.2-3B 作为 backbone，将音乐 ID 编码为 RQ-KMeans 残差量化 Semantic ID（L=3，每层 256 码本），得到三级层次 codebook（genre→style→variant）。  
- 共享 SFT anchor：先 continued pre-training 对齐新增 SID 词表，再在 12.8M 创作事件上做下一首音乐 SID 的监督微调，prompt 做 answer-conditioned masking，并加入多种 prompt 增广。  
- 比较三种后训练：DPO（offline preference pairs，sequence-level sigmoid loss）、GRPO（online rollouts + group-normalized advantage，使用 dense hierarchical-prefix reward）、SDPO（on-policy self-distillation，teacher 为 feedback-conditioned 冻结 anchor）。  
- 评估指标：Hierarchical Recall@K（L1/L1+L2/Full 前缀命中）和 exact-match Recall@K。

**关键实验与数字**  
在工业级平台 30 天窗口数据上，100K train / 20K test。DPO 在 R@1 上达到 2.71%（SFT 2.46%），L1 命中 36.39%（SFT 34.56%）；GRPO 与 SFT 持平；SDPO 全面回退，L1 掉到 29.28%。非生成式 baseline 最强 item co-occurrence R@1 仅 1.10%。换用 512×3 codebook 后排序不变。在线 A/B 测试显示 DPO ranker 相对现有模型持续 +0.2% 到 +0.6% 的正向提升。机制诊断：GRPO 在 65% 的 step loss 为零，K=8 时 81% 的 group 内 reward variance 为零，K=32 仍有 52.8% 零 variance；提高温度、nucleus、KL 正则等干预只能制造多样性但直接崩 recall。训练成本 DPO 29.4 GPU-hours，SDPO 196.2（6.7×），GRPO 481.75（16.4×）。

**最值得记住的一句话**  
低熵 SFT anchor 采样出互不重复但奖励不可区分的 rollout，使在线策略方法无梯度信号，因此简单 DPO 是稀疏奖励生成式推荐的最强默认。

---
title: 'Generative Contextual Ranking: Request-Level Global Optimization of Recommendation
  Slates'
title_zh: 生成式上下文排序：请求级全局优化推荐列表
authors:
- Lawrence Liu
- Wenjie Hu
- Renjie Jiang
- Bin Kuang
- Xuezhu Tian
- Li Yu
- Bin Ren
- Maggie Wu
- Songbin Liu
- Peng Wu
affiliations:
- Meta AI, Menlo Park, USA
arxiv_id: '2612.25623'
url: https://arxiv.org/abs/2612.25623
pdf_url: https://arxiv.org/pdf/2612.25623
published: '2026-12-15'
collected: '2026-12-17'
category: RecSys
direction: 生成式重排 · 请求级 slate 全局优化
tags:
- Generative Ranking
- Slate Optimization
- Autoregressive Decoding
- Policy Layer
- HSTU
- GPU Serving
one_liner: 自回归地在请求级构建有序 slate，策略内嵌解码循环、无 SID 直接选真实 item，吞吐提升约10倍
practical_value: '- 在重排/精排阶段引入候选间 causal attention，让每个 candidate 看到同请求已选前缀；不学 SID，直接
  decode 上游候选集，可作为现有 ranker 的轻量替代或后置 reranker。电商信息流、广告列表可直接复用。

  - 策略层内嵌 GPU：把多样性、类目/品牌限制、已有曝光约束写成 boolean mask + 加分/减分，在解码循环内 tensor 化执行，避免每次步进
  CPU 同步。广告重排里相似素材/同店铺间隔、预算上限都能照做。

  - 自回归排序上线要解决吞吐：KV cache 复用 encoder/prefix，动态 batching，AOT 编译前静态 unroll 固定 slate
  长度并消除分支，可把吞吐提升约 10×；团队若做 Token 级/step 级生成式排序可参考这些工程 trick。

  - 曝光偏差可通过 closed candidate set + short decoding horizon + 条件预测而非模仿 logged order
  缓解；可按场景调节每请求构建长度，用 multi-forward dynamic pagination 各 surface/人群走不同长度，降低长 horizon
  漂移。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现代排序多为 pointwise，独立给每个 user-item 打分，但线上按有序 slate 消费，item 效用受同请求前项影响；近重复内容被排在一起，靠下游规则硬拉多样性，缺乏全局一致性。生成式推荐（如 OneRec）通常基于 SID，需重建词表和检索栈，难落地。GCR 想保留生成式上下文建模能力，又只做轻量改造，直接在真实候选上自回归构建请求级 slate。

### 方法关键点
- 架构：HSTU encoder 编码 UIH + 用户特征；decoder 对候选做两类 attention——cross-attend 用户上下文、causal-attend 已选前缀 O_<s，逐位置预测多任务 engagement。
- 训练：teacher forcing 在 logged impressed sequence 上并行前向；因果 mask 让位置 s 仅看前 s-1 个 impressed items；loss 按任务内平均再加权求和（BCE/回归）。
- 推理：候选集固定 K，逐步 greedy decoding；policy layer 把多任务预测映射为标量，叠加多样性/业务约束（不可行置 -∞），并在 GPU 图内以 tensor mask 执行，避免 CPU-GPU 往返。
- 服务优化：KV cache、batch inference、multi-forward dynamic pagination、AOT 编译（静态 unroll、分支消除、有界动态形状）整体吞吐约 10×，可同硬件替换生产 ranker。

### 关键结果
- 离线：in-house 短视频平台，GCR 相对 pointwise LSR 的 NE 随位置提升，位置 1 约 -0.09%~-0.19%，位置>5 约 -0.73%~-1.97%，整体 -0.48%~-1.31%。
- 在线 A/B：作为 post-LSR reranker vs generator-evaluator，Watch Time +0.60%、View Count +0.23%、Reshare +2.84%、Follow +4.85%。
- 公开 KuaiRand：GCR 在 click/like/long-view 上超过 depth-matched HSTU（如 1K click 0.7424 vs 0.7411），Seq2Slate 显著更低。

值得记住：把上下文注意力和策略约束写进同一个编译后 GPU decoding loop，让请求级 slate 构建在真实候选上以 10× 吞吐优化落地，并能同时提升多项线上互动。

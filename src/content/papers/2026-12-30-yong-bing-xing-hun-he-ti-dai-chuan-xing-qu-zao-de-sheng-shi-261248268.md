---
title: Replacing Serial Denoising with Parallel Mixtures for Generative Recommendation
title_zh: 用并行混合替代串行去噪的生成式推荐
authors:
- Siran Chen
- Songming Zhang
- Yunqi Mi
- Yuxiao Luo
- Beibei Kong
- Lei Cheng
- Chengxiang Zhuo
- Zang Li
affiliations:
- Tencent
- Nanjing University
- The Hong Kong Polytechnic University
arxiv_id: '2612.48268'
url: https://arxiv.org/abs/2612.48268
pdf_url: https://arxiv.org/pdf/2612.48268
published: '2026-12-30'
collected: '2026-12-31'
category: GenRec
direction: 生成式推荐 · 离散扩散加速 · Semantic ID
tags:
- Generative Recommendation
- Discrete Diffusion
- Semantic ID
- One-Pass Decoding
- Mixture Model
- Inference Acceleration
one_liner: 将离散扩散推荐的跨位置依赖从串行去噪深度迁移到并行分支宽度，实现单次前向精确全量打分
practical_value: '- 生成式推荐在线推理延迟瓶颈时，可把多步去噪/beam search替换为**单次backbone + 并行分支混合解码**：所有分支共享一次history编码，只增加输出投影；在LLaDA-Rec/DiffGRM/DiffuRec上插件式加速23–140×，batch场景可达82–247×。

  - **全量catalog打分不要用朴素tensor展开**：参考FlashJUMP的fused CUDA tile扫描，gather SID token logits、按位置累加、logsumexp跨分支、叠加HAT校正都在chip内完成，避免branch×item中间张量；在A100上把4.28ms降到0.35ms。

  - **Semantic ID唯一性很关键**：用球形量化+正交子空间+最终联合赋值保证item-to-SID一对一，避免OPQ/RQ-VAE导致的code collision和item不可区分问题；业务上迁移生成式召回时，应优先保证唯一码。

  - HAT的可借鉴点：用**历史交互的SID位置匹配核**（centered product kernel）+最近偏好池化做候选级指数倾斜，能局部修正mixture模式的整体权重，且不增加分支宽度或额外backbone前向，适合补足用户短周期兴趣变化。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
离散扩散推荐虽然生成一致性更好，但推理仍是串行：每轮去噪都要等待上一轮并重跑backbone，beam search还会按宽度放大计算。已有加速方法多是在缩短去噪轨迹，质量受限于其模仿的串行过程。关键观察是：推荐面对有限已知catalog，只关心终端联合分布，中间去噪状态并不必要。因此跨位置依赖不应只在串行深度里表达。

## 方法关键点
- **JUMP**：backbone仅前向一次产生共享target states，N个并行分支各自预测位置级SID分布，user gate混合成联合分布 q(c|h)=Σ_m π_m ∏_j p_mj(c_j|h)。这是非负CP分解，依赖来自token偏好在分支间的协方差；单分支退化为独立乘积。
- **SID构造**：在正交子空间做球形量化，再联合赋值保证唯一item-to-code映射，避免residual quantization的顺序耦合和code collision。
- **HAT**：对JUMP结果做历史感知指数倾斜。用centered product kernel衡量候选与历史item的SID位置匹配，配signed weights；同时池化最近偏好向量，得到item级校正u(h,i)，作用于完整SID概率。
- **FlashJUMP**：共享history K/V、目标位置只算query/FFN；fused CUDA tile扫描完成候选打分，不落地branch×item矩阵，保证精确top-k。
- **训练**：先denoising预训练backbone，再把所有target位置mask后联合微调backbone+JUMP+HAT，损失为L_item+λ_SID L_SID。

## 关键实验
在Amazon Reviews 2014/2023共6个数据集上，SwiftDiff全面超过SASRec、TIGER、HSTU、ActionPiece、RPG、BARGE、LLaDA-Rec、DiffGRM等baseline；Beauty R@10 0.0989 vs DiffGRM 0.0876，Instruments NDCG@10提升14.1%。插件式用于LLaDA-Rec、DiffuRec、DiffGRM，单请求延迟23–140×下降且精度不降；LLaDA-Rec从20.02ms降至0.37ms，DiffGRM从17.60ms降至0.77ms。分支数N=1已超过4-step decoder，N=32最优；去掉HAT R@10降4.1%，FlashJUMP将解码延迟从4.28ms压缩到0.35ms。

## 最值得记住的一句话
在有限catalog的生成式推荐里，跨SID位置依赖可以由并行分支宽度表达；保持任意top-k排序所需分支数不超过k，与codebook大小无关。

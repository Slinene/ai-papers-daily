---
title: Scale-aware Identifiers for Generative Recommendation
title_zh: 生成式推荐的尺度感知语义标识符
authors:
- Peiyao Xiao
- Juan Zha
- Zheng Li
- Huiyuan Chen
- Chaosheng Dong
- Xiaoyu Lu
- Kaiyi Ji
- Haiyang Zhang
affiliations:
- University at Buffalo
- Amazon
arxiv_id: '2612.36146'
url: https://arxiv.org/abs/2612.36146
pdf_url: https://arxiv.org/pdf/2612.36146
published: '2026-12-22'
collected: '2026-12-23'
category: GenRec
direction: 生成式推荐 · Semantic ID
tags:
- Generative Recommendation
- Semantic ID
- Residual Quantization
- Codebook Utilization
- Quantile Binning
one_liner: 用投影系数缩放残差并量化幅度 token，显著降低 SID 碰撞并提升生成式推荐性能
practical_value: '- 替换 SID tokenizer 时优先试 SRQ：只把残差更新从 v−e 改为 v−λe，不用改模型和训练框架；对 RQ-VAE
  与 RQ-KMeans 都有效，可在已有生成式推荐流水线快速验证。

  - 若 item 量较大但 SID 碰撞高（尤其 codebook 层数少、首层 codebook 使用率低），优先加 magnitude tokens 而不是增加
  codebook 层数；用 level-wise quantile binning 保证每 bin 样本均衡，B=32 已接近收益饱和。

  - 注意序列长度与解码难度 trade-off：已有 3 层 codebook 且 SID 唯一性足够时，code-only 更稳；可先统计碰撞率和 codebook
  usage 再决定是否加 magnitude。

  - LLM-based SFT-RL 路线中仅替换 tokenizer、不改 reward 即可涨点，说明 tokenizer 质量是性价比很高的优化点；后续可为
  magnitude tokens 设计更强的对齐 reward。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**

生成式推荐依赖 Semantic ID，但标准 RQ-VAE / RQ-KMeans 在每层选 codeword 后直接减 e，忽略残差在 codeword 方向的投影大小，导致残差非正交、范数非最小，后续层重复编码同一方向信息，codebook 利用率低、SID 碰撞高。

**方法关键点**

- 提出 SRQ：每层计算投影系数 λ=⟨v,e⟩/||e||²，选择最小化 ||v−λe|| 的 codeword，更新 v←v−λe，使残差与所选 codeword 正交。
- 将连续 λ 经 level-wise quantile binning 离散为 B 个 magnitude tokens，与 codeword tokens 拼接成 SIGER-ID (c1...cL,b1...bL)，保持自回归生成兼容，无需额外回归头。
- 可插拔于 two-stage、unified soft-id 训练、LLM-based SFT-then-RL；统一训练中软分配改为按 scaled codeword 距离计算。

**关键结果**

在 Amazon Beauty/Toys/Sports/Pet/Office 上验证。SRQ-VAE 首层 codebook 使用率从 158/256、117/256、134/256 提升到 256/256，Beauty 熵 6.97→7.73；B=32 时 SID 碰撞从 5.26%/9.62%/9.48% 降到 0.21%/0.48%/0.69%。Two-stage 相对 RQ-VAE 最高提升 9.6% Recall@5、9.9% NDCG@5；Unified 在 Beauty NDCG@5 +2.4%、Pet Recall@10 +8.0%；LLM-based Office 全部指标最优，较 MiniOneRec HR@3 +5.9%、NDCG@3 +4.2%。2 层 SRQ-VAE 碰撞 1.68–3.28%，而 RQ-VAE 高达 43.44–53.47%。

最值得记住的一句话：把残差量化中“方向”和“幅度”同时编码进 SID，能以很小成本显著降低碰撞、提升生成式推荐效果。

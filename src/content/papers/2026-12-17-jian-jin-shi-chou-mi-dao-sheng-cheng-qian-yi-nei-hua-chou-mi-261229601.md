---
title: Internalizing Dense Recommendation Knowledge for Generative Recommendation
  via Progressive Transfer
title_zh: 渐进式稠密到生成迁移内化稠密推荐知识
authors:
- Yuxi Huang
- Silin Zhou
- Chenhao Wang
- Rui Zhang
- Shen Gao
- Shuo Shang
affiliations:
- University of Electronic Science and Technology of China
arxiv_id: '2612.29601'
url: https://arxiv.org/abs/2612.29601
pdf_url: https://arxiv.org/pdf/2612.29601
published: '2026-12-17'
collected: '2026-12-21'
category: GenRec
direction: 生成式推荐 · Dense→Generative 迁移
tags:
- Generative Recommendation
- Dense Recommendation
- Knowledge Transfer
- Semantic ID
- Encoder-Decoder
one_liner: 提出 DEGET 三阶段 Encode-Express-Internalize 框架，将稠密匹配知识迁移到生成式推荐 encoder-decoder，纯生成推理超越混合基线
practical_value: '- 复用已有 DR/DSSM 模型的 item embedding 作为生成式推荐的锚点：在电商生成式召回中，SID token
  输入容易丢失 item 级个性化信息，可将冻结 dense vector 与 SID token embedding 加和后过 LayerNorm，在零额外推理支路下提升
  SID 生成质量。

  - 采用三阶段训练降低端到端训练风险：先全 catalog InfoNCE 训练 encoder + projector，再冻结 encoder 只训练 decoder
  与 SID embedding，最后小学习率联合微调；适合从已有精排/召回模型初始化生成式 query 或商品 ID 生成模型。

  - 保留 item-specific bias 和全 catalog 负采样，在稠密预训练阶段强化用户偏好判别，会比直接 token-level NLL 更能学到
  catalog 级区分度，尤其对大目录电商场景。

  - 该迁移策略与具体 SID tokenizer 解耦：已验证在 TIGER / ActionPiece 保留原 tokenizer 也能显著提升，因此业务上可先固定已有
  tokenization，只替换训练流程。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：生成式推荐（GR）通过自回归预测 Semantic ID 实现端到端检索，但性能常落后于稠密推荐（DR）。已有工作把 DR 知识用于 SID 构造或保留并行稠密检索支路，未直接提升生成模型本身。作者将问题归结为三个表示缺口：语义-协同表示缺口、稠密-生成能力缺口、SID 接地缺口。

**方法关键点**：
- DEGET 采用 Encode–Express–Internalize 三阶段迁移。
- DE 阶段：学习 semantic projector + encoder，在全 catalog dense matching 下用 InfoNCE 优化，得到语义-协同 item representation；冻结后作为 RQ-VAE 输入量化 SID，使协同信号进入 SID。
- GE 阶段：冻结 encoder 与 projector，仅优化 decoder 和共享 SID embedding，用 dense history 条件生成 SID，使 SID embedding 接在稠密偏好知识上。
- T 阶段：历史输入改为 SID token embedding 与对应冻结 item representation 相加后 LayerNorm，联合微调 encoder-decoder，完成 DR 知识内化，且无需额外 DR 推理路径。

**关键结果**：
- Amazon 2014 Beauty/Sports/Toys 上，DEGET 全面超过 DR、GR、Hybrid 基线；相对 LIGER 的 NDCG@10 平均提升 11.86%。
- 保留 TIGER / ActionPiece 原 tokenizer 情况下应用 DEGET 转移，NDCG@10 平均分别提升 21.03% 和 13.10%，说明策略可泛化。
- 消融显示三阶段缺一不可：缺 T 时 DE+GE 大幅低于 DE，缺 GE 的 DE+T 也降低。
- 迁移效率：T 阶段相对 DE 保留约 97.6% 的 NDCG@20，GE 仅为 76.0%；T-stage encoder 用原 DE head 评估仍保留约 81.8% NDCG@20。

**最值得记住的一句话**：DR 的全目录判别能力可以通过“先编码稠密知识、再表达生成、最后内化”逐级进入生成式推荐，且线上保持纯生成式推理。

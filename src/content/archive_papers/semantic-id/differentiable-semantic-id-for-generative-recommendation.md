---
title: "Differentiable Semantic ID for Generative Recommendation"
authors: "Junchen Fu, Xuri Ge, Alexandros Karatzoglou, Ioannis Arapakis et al. (7 人)"
affiliation: "University of Glasgow × Shandong University × Amazon × Telefónica Scientific Research × Leiden University"
date: 2026-01
venue: "SIGIR 2026"
idea: "如果两件商品的文案相似，用户却很少在相同的购物路径里选择它们，推荐模型能否让它们的语义 ID 分开？DIGER 让下一物品预测的梯度参与分码，训练初期允许商品尝试其他候选码字，后期再稳定下来。B-Shop 上，直接用直通估计器联训的 Recall@10 只有 0.0134，DIGER 达到 0.0683，超过冻结索引的 0.0610。"
paperUrl: https://arxiv.org/abs/2601.19711
codeUrl: https://github.com/junchen-fu/DIGER
tags:
- Semantic ID
- Differentiable Tokenization
- Gumbel-Softmax
- Codebook Collapse
- Generative Recommendation
topic: semantic-id
topic_name: Semantic ID
topic_icon: "🗂"
unverified: false
---

## 核心贡献

**DIGER 让推荐误差直接改变物品如何分码。** 它保留了推荐器看到的离散 token 序列，同时让多个候选码字按概率分到梯度。这样，模型在训练初期选错一个码字时，仍有机会学到更适合预测下一次交互的分法。

## 为什么推荐器要参与分码

以相机为例，两款外观和文案接近的机身可能适配不同的镜头。只要求从编码重建商品内容，量化器有理由把它们放得很近。要根据机身预测用户接下来会买哪支镜头，卡口的区别却可能比外观更有用。TIGER 先学好并冻结 SID，推荐器只能适应已有分组。ETEGRec 通过交替蒸馏在两边传递信息。DIGER 则让生成损失沿分码过程直接回传。难点在于，分码也决定了模型要预测的标签，早期少数码字一旦反复胜出，就可能让其余码字得不到足够训练。

## 如何让离散 ID 可训练

![Figure 3 — STE 与 DIGER 的对比。上半部 STE 硬选码（路径 1-3-2），梯度只回到被选中的那一个码字（Hard Update）；下半部 DIGER 在 logits 上加 Gumbel 噪声，可能把第二位从码 3 改选成码 2（路径变成 1-2-2），并让梯度按 Gumbel-Softmax 概率分到多个候选码字（Soft Update），噪声尺度再由不确定性衰减逐步收掉](/ai-papers-daily/figures/differentiable-semantic-id-for-generative-recommendation/fig1.png)

**前向选一个码，反向更新多个码。** 从预训练 RQ-VAE 出发，每层将物品残差与候选码字的相似度记作 ℓ。DRIL 给各候选加 Gumbel 噪声 g，前向用 argmax(ℓ + g) 生成离散 SID，反向经过 softmax((ℓ + g) / τ) 加权的码向量传播梯度。生成器学习自回归预测下一件物品的 SID，量化和重建损失约束表示漂移。联训阶段省去 RQ-VAE 解码器，直接在量化表示上计算重建项。

![Figure 4 — 两种不确定性衰减。SDUD 按生成损失下降直接缩小 Gumbel 噪声的标准差，从高不确定性探索平滑过渡到低不确定性利用；FrqUD 改为按滑动平均使用频率设阈值，只给超过阈值的热门码继续加噪，低频码保持确定性选择](/ai-papers-daily/figures/differentiable-semantic-id-for-generative-recommendation/fig2.png)

**为什么只降温不够？** 对同一次采样，正温度 τ 改变软分布的尖锐程度，却不会改变最大值的位置。验证和推理按无噪声的相似度选码，要让训练选码也稳定下来，就得控制噪声本身。SDUD 随生成损失下降减小噪声尺度，固定损失时的平衡点为 σ* = max(0, √Lgen − λ)。FrqUD 按滑动平均频率筛选，只给使用频率超过 r/K 的热门码加噪，让低频码保持确定性。两者可以组合。

## 实验与消融

**主结果（表 1–3）。** 三个数据集均按用户留一、全库排序评测。主干是 6 层编码器和 6 层解码器的 T5，隐藏维度 128，使用三层各 256 个码字，另加一位处理冲突。固定使用 FrqUD 与冻结索引的 TIGER 比，B-Shop、I-Shop、Yelp 的 Recall@10 分别从 0.0610、0.1058、0.0407 提升至 0.0683、0.1138、0.0432，相对增长 12.0%、7.6%、6.1%。两种衰减合用在 B-Shop 达到 0.0696，I-Shop 上单用 FrqUD 更好。Yelp 上 DIGER 的 NDCG@10 为 0.0227，略低于 LETTER 的 0.0231。

| 数据集 | TIGER R@10 | DIGER R@10 | 相对提升 | TIGER N@10 | DIGER N@10 |
| --- | ---: | ---: | ---: | ---: | ---: |
| B-Shop | 0.0610 | 0.0683 | +12.0% | 0.0331 | 0.0372 |
| I-Shop | 0.1058 | 0.1138 | +7.6% | 0.0797 | 0.0844 |
| Yelp | 0.0407 | 0.0432 | +6.1% | 0.0213 | 0.0227 |

表中 DIGER 统一采用 FrqUD。R@10 和 N@10 分别指 Recall@10 和 NDCG@10。相对提升按论文表 3 中的 Recall@10 计算。

**拆开看增益（表 4）。** B-Shop 上保留 Gumbel 和软更新、关闭衰减时，Recall@10 为 0.0679。以此为共同起点，单独去掉 Gumbel 降至 0.0283，单独去掉软更新降至 0.0650。加回 FrqUD 升至 0.0683，绝对增量只有 0.0004。在这组实验里，最值得优先复现的是早期随机探索。

## 怎样识别码本塌缩

![Figure 6 — 三个诊断指标各自说不同的话。左：相邻轮次换码率，STE 剧烈抖动而三条 DIGER 曲线贴近 0；中：相对预训练初值的累计换码率，w/o UD 最低（<15%）但并不是最好的模型；右：训练采样与推理确定性选码的一致率，w/o UD 长期卡在 0.4，说明它训练用的码和推理用的码经常不是同一个](/ai-papers-daily/figures/differentiable-semantic-id-for-generative-recommendation/fig3.png)

**把码本利用率和分码稳定性分开验证。** 图 6 同时追踪相邻轮次换码率、相对预训练初始值的累计换码率，以及训练采样与推理确定性选码的一致率。STE 的训练和推理完全一致，跨轮次的 ID 却剧烈变化。相反，始终加噪的模型相对初始值累计换码不到 15%，训练与推理仍经常选到不同的码。图 7 还显示，首层码字看起来都相对均匀，深层才暴露出明显的塌缩。

![Figure 7 — 最佳 checkpoint 上四种方法、三个量化层的码字使用分布（每格 16×16 共 256 个码字，颜色越深用得越多）。Layer 0 四种方法看起来都相对均匀，到 Layer 1 和 Layer 2 才暴露差异：STE 和 w/o UD 大片发白，说明深层才是码本塌缩真正发生的地方](/ai-papers-daily/figures/differentiable-semantic-id-for-generative-recommendation/fig4.png)

## 证据的边界

三个数据集各有约 1 万至 2 万件物品，平均历史只有 8 至 10 次交互。正文只给出 B-Shop 的详细组件消融和漂移曲线，尚难判断结论能否推广到大码本和持续上新的商品库。论文没有量化换码后重建索引、回填历史序列和服务版本切换的成本。附录证明了放开分码参数能扩大可选解的范围，实际训练能找到多好的解，仍取决于优化过程。

## 迁移到持续更新的商品库

**复现实验建议。** 固定预训练码本、数据切分、解码预算和冲突处理，依次比较冻结 SID、确定性直通联训、Gumbel 加软更新、再加 FrqUD。每轮对同一批商品做无噪声编码，按层记录有效码字数、首个变化位置和整串碰撞率。评测时使用与当前模型同版本的历史编码和候选索引，再单独测一次沿用旧索引的损失。这样能区分联训带来的推荐收益和索引滞后造成的回退。若深层塌缩而前缀稳定，还可单独验证只解冻末层的收益与重建成本。

## 一句话评价

最有启发的结果是，换码最少的模型未必最好。值得追踪的是哪些商品换了码、哪些层失去了区分能力，以及最终部署时的确定性编码能否保留训练收益。

[论文全文（arXiv v3）](https://arxiv.org/pdf/2601.19711v3) · [作者代码](https://github.com/junchen-fu/DIGER)

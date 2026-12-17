---
title: 'FiGen: Fine-Grained Generation for Interaction-Enhanced Pre-Ranking in Short-Video
  Search'
title_zh: FiGen：短视频搜索预排序的细粒度生成式对齐框架
authors:
- Xiaohua Qi
- Zan Li
- Xiaoze Jiang
- Jingwei Zhuo
- Kaiqiao Zhan
- Xuanping Li
affiliations:
- Kuaishou Technology
arxiv_id: '2612.22932'
url: https://arxiv.org/abs/2612.22932
pdf_url: https://arxiv.org/pdf/2612.22932
published: '2026-12-14'
collected: '2026-12-17'
category: RecSys
direction: 双塔预排序 · 生成式对齐
tags:
- Pre-Ranking
- Two-Tower
- CVAE
- Generative Alignment
- Short-Video Search
one_liner: FiGen 用双向 CVAE 生成细粒度对侧表征，替代平均对齐，在双塔预排序中注入多级语义与多样性且保持效率
practical_value: '- **生成式对齐替代平均对齐**：在双塔粗排/召回中，若一个 query 对应多个语义簇（如不同意图），不要用 DAT/HIT
  那样的平均正样本对齐，而是训练一个条件生成器（CVAE）从 query 侧生成多个候选 item 的表示，覆盖簇多样性。

  - **多级 relevance 标签构造**：工业日志天然有曝光、点击、长播、互动等强弱信号，可按来源与反馈构造有序多级标签（如 0-5），并用 level
  embedding 作为生成条件；比二分类更细，且实验表明多级比二元在 MovieLens 上提升更明显。

  - **在线服务保持双塔解耦**：生成器只在训练时更新，线上冻结；query 侧用 hash-seeded 采样生成 R×K 个表示（保证确定性），再用 target-aware
  attention 聚合后进入 tower，item 侧仍可离线预计算；Query tower 延迟仅从 12.43ms 增至 12.60ms。

  - **CVAE 训练细节**：使用 KL annealing（β 从 0 线性升到 0.1，warmup 3000 步）防止后验坍塌；用 stop-gradient
  隔离生成器与主任务梯度，避免主塔被生成目标干扰。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
短视频搜索的预排序需在严格延迟下给数千候选打分，主流双塔结构虽高效但缺少早期跨侧交互，难以捕捉 query 相关的细粒度匹配。已有交互增强方法（DAT、HIT）采用判别式对齐，将 query 或 video 表示拟合成对侧正样本的平均表示，但在短视频场景中，同一 query 的相关视频常形成多个语义簇，平均表示落在簇间或偏向大簇，导致细粒度监督被平滑、语义多样性坍塌。

## 方法关键点
- **生成式对齐范式**：FiGen 用双向 CVAE（Q2V 和 V2Q）替代平均对齐，从 query 侧生成多个精细 video 侧表示，反之亦然。
- **Inter-Level 生成**：利用有序 relevance 级别（LVS 中 0-5 共 6 级）作为条件，学 level embedding，使生成覆盖不同匹配强度。
- **Intra-Level 生成**：每个 level 内采样 K 个 latent code，生成多样表示，建模同一级别内的意图/内容差异，形成 R×K 生成网格。
- **Target-Aware Attention**：以当前侧表示（如 XQ）为 query，对生成网格做注意力聚合并残差注入 tower，只选最有信息量的对侧语义。
- **训练与隔离**：训练时用候选真实表示做重构 + KL 正则；推理时从先验采样并 hash-seeded 保证确定性；用 stop-gradient 隔离生成器和主任务梯度，用 KL annealing 防后验坍塌。

## 关键结果
在工业 LVS 数据集（664M sessions, 13B pairs）上，FiGen AUC 0.7867、Recall@50 0.6452、MRR@50 0.3172，均优于 HIT（0.7764/0.6334/0.3058）；在三个公开基准上均最优，相对 DSSM 的相对提升在 Alibaba 达 46.17%、MovieLens 13.12%、Amazon 10.15%。在线 A/B 测试中，AQRR 下降 0.151%、VPD 提升 0.232%、Top-4 SR-PVR 提升 0.143%，query tower 推理延迟仅从 12.43ms 增至 12.60ms。消融显示生成模块、采样、多级条件、注意力聚合均带来明显增益，且生成分布与原始表征的 MMD 明显低于均值解码。

## 最值得记住的一句话
用 CVAE 生成一组覆盖多语义簇的对侧表征，替代平均对齐，在保持双塔预计算效率的同时大幅提升细粒度匹配能力。

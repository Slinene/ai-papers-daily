---
title: 'GReCF: Generative Recommendation via Continuous-Space Collaborative Filtering'
title_zh: GReCF：连续空间协同过滤的生成式推荐
authors:
- Zhongzheng Wang
- Zhewei Li
- Yuanhe Tian
- Quanming Yao
- Shuxin Zheng
affiliations:
- Harbin Institute of Technology
- Tianjin University
- Beijing Zhongguancun Academy
- Zhongguancun Institute of Artificial Intelligence
- Tsinghua University
arxiv_id: '2612.30575'
url: https://arxiv.org/abs/2612.30575
pdf_url: https://arxiv.org/pdf/2612.30575
published: '2026-12-18'
collected: '2026-12-21'
category: GenRec
direction: 生成式推荐 · 连续空间协同过滤
tags:
- Generative Recommendation
- Collaborative Filtering
- Diffusion Model
- Multi-Interest
- Masked Training
- Cold Start
one_liner: 将生成式推荐建模为连续空间协同偏好补全，用多兴趣主题锚定与掩码兴趣训练实现协同外推
practical_value: '- **多兴趣主题表示 + 锚定生成**：将用户历史商品/内容按语义聚类为自适应数量的主题原型（如 3-8 个），每次生成或推送锚定一个主题，避免传统单
  embedding 混合多兴趣导致的模式坍缩。电商推荐可直接借鉴：对用户历史点击/加购商品做 CLIP 嵌入聚类，生成 banner 或创意时按主题比例采样锚定。

  - **masked-interest training 实现兴趣外推**：训练时随机隐藏目标主题，强制模型从剩余主题重建目标图像。这一 trick 可迁移到任何条件生成推荐模型，让模型学习主题间共现关系，从而在用户画像稀疏时推断未表达兴趣。适合新品冷启动或跨品类推荐场景。

  - **残差偏好注入冻结扩散模型**：不微调基础模型，仅在交叉注意力层添加可训练的偏好注意力分支和门控，以残差方式注入用户/主题条件。这大大降低训练成本，保留预训练模型生成质量，工程落地友好；对已有
  Stable Diffusion/SDXL 等生成引擎可直接增加轻量适配器。

  - **LLM Judge 来源归因监控生成质量**：用 LLM 将生成内容分类为 Direct History / CF Extrapolation / Other，量化生成推荐是否基于历史证据、协作证据或无关。在业务上可作为可解释性和安全监控指标，及时发现无支撑生成内容。'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

**动机**：传统推荐只能从固定目录选择，无法满足用户未表达的偏好。生成式推荐通过在连续物品空间创作新内容突破目录限制，但核心难题是如何在保留用户个性化偏好的同时，可靠地外推到历史之外。现有方法缺乏对协同证据驱动外推的显式建模，本文将其形式化为连续空间协同偏好场补全。

**方法关键点**：
- 将用户偏好视为部分可观察的连续场，结合用户侧 CF（相似用户历史聚合）和物品侧 CF（共现区域核）完成补全，形成用户条件生成分布。
- GReCF 实现：自适应多兴趣主题表示用户历史（聚类为 Ku 个主题原型，保留权重），每次生成锚定一个主题；在冻结扩散模型上添加残差偏好注意力分支，分别注入用户全局画像和主题锚定条件；共享训练近似用户侧 CF，masked-interest training（随机隐藏目标主题，用另一可见主题锚定重建）近似物品侧 CF，学习主题间转移。
- 构建 CIGR 合成数据集（1 万用户、10 万图像、100 万正交互），包含用户相似性和共现模式；引入 LLM Judge 进行来源归因，区分 Direct History、CF Extrapolation、Other。

**关键实验**：在 CIGR、MovieLens-CF5K、PixelRec50K-GT50 上对比 ViPer、REBECA、GNR、NaviGen。GReCF(SD1.5) 在 CIGR 上 7 个排序指标 5 个最佳，MovieLens 上全部 7 个最佳，PixelRec 上 5 个领先或并列；生成质量方面，CIGR 上 LPIPS 最低 0.5047、Aesthetic 最高 6.8596、Coverage 0.9464；来源归因支持率三数据集分别 95.18%、99.13%、94.43%，CF 比例 16.53%、31.78%、46.93%，Other 低。消融显示去除多兴趣、锚定或掩码训练分别导致 HR@10 下降、覆盖率下降、外推比例锐减。冷启动 5 轮平均 CLIP Sim 0.7281，CF 支持持续存在。

**最值得记住的一句话**：生成式推荐不仅要复现历史偏好，更要通过协同证据在连续空间中安全外推；masked-interest training 是实现这一点的关键 trick。

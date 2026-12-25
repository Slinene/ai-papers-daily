---
title: 'DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts'
title_zh: DESA：面向强化专家合并的交付能量谱分配
authors:
- Hongbo Zhao
- Fanhu Zeng
- Mingkun Yang
- Fei Zhu
- Zhibo Yang
- Shuai Bai
- Gaofeng Meng
- Zhaoxiang Zhang
affiliations:
- Institute of Automation, Chinese Academy of Sciences
- University of Chinese Academy of Sciences
- Imperial College London
- Alibaba Token Hub, Alibaba Group
- CAIR, HKISI-CAS
arxiv_id: '2612.39741'
url: https://arxiv.org/abs/2612.39741
pdf_url: https://arxiv.org/pdf/2612.39741
published: '2026-12-22'
collected: '2026-12-25'
category: Training
direction: 模型合并 · 强化学习谱能量分配
tags:
- Model Merging
- RLVR
- Spectral Methods
- Task Vectors
- Delivered-Energy
- LLM
one_liner: 针对 RLVR 专家合并，提出 DESA 通过显式重分配专家级交付能量与保留底限，实现更均衡的轴恢复
practical_value: '- 多域 RLVR 专家合并时，不要直接使用面向 SFT 的稀疏化或谱合并；DESA 的 delivered-energy 均衡（budget
  equalization + retention floor）可直接借鉴：对每个专家的更新能量做显式预算控制，避免高能专家主导合并后的模型方向。

  - 低精度表示下的稀疏性不可靠，工程上对 task vectors 做量化/压缩前应先验证基于稀疏性的裁剪是否稳定，DESA 表明直接稀疏化会导致能力丢失。

  - 保留一个共享的 spectral frame，仅调整各专家的能量分配，适合电商/广告中多业务域 RLHF/RLVR 策略模型合并，可做为增量维护多域专家库的轻量方案。

  - 合并时加入 retention floor（保留底限）防止对预算敏感的能力域被过度压缩，对多场景策略模型合并有实际指导意义。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**  
RLVR 已成为基础模型后训练的关键阶段，各域独立 RLVR 会产生多个专家模型，需要合并到单一模型以降低部署成本。现有合并方法多为 SFT 设计，忽视 RLVR 更新的结构特性。论文发现 RLVR task vectors 呈现两个关键性质：低精度表示下出现明显稀疏性，且不同专家之间更新能量高度异质。这些特性使基于稀疏化的启发式方法不可靠，并导致现有谱方法产生不均匀、供给决定的 delivered-energy 分配，严重影响合并后的轴方向恢复。  
**方法关键点**  
DESA 保留共享谱框架，显式重分配专家级 delivered-energy。引入 controlled budget equalization 跨专家实现预算均衡，同时设置 retention floors 防止对预算敏感的能力域被过度压缩。相比直接稀疏化或谱合并，DESA 在能量分配上从供给驱动转为显式控制。  
**结果**  
在语言与视觉语言 RLVR 专家池上，DESA 在平均准确率和 recovery 上一致优于强基线，验证了显式 delivered-energy 分配是合并 RL 训练专家的关键要素。

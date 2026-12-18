---
title: 'AutoCV-Bench: Can Frontier Models Autonomously Solve Computer Vision Problems?'
title_zh: AutoCV-Bench：前沿模型能否自主解决计算机视觉问题？
authors:
- Hanoona Rasheed
- Mohammed Irfan Kurpath
- Mohamed Atef Abouelhadid
- Ankan Deria
- Diaa Addeen Abuhani
- Mazen Hany
- Jaseel Muhammad
- Fadillah Adamsyah Maani
- Md Haider Zama
- Bin Ren
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence
- University of Central Florida
- University of California, Merced
- Apertix
arxiv_id: '2612.29408'
url: https://arxiv.org/abs/2612.29408
pdf_url: https://arxiv.org/pdf/2612.29408
published: '2026-12-17'
collected: '2026-12-18'
category: Agent
direction: Agent自主CV工程基准评估
tags:
- Agent
- Computer Vision
- Benchmark
- LLM
- Autonomous Engineering
one_liner: 评估前沿模型作为CV代理自主构建视觉系统的能力，发现专家指导模式可提升性能并降低59% token成本
practical_value: '- **委托架构降本增效**：将前沿模型作为“CV Expert”指导固定编码代理，而非端到端独立执行，可将分数从68.9提升至69.5，同时token成本降低59%。在推荐系统的Agent化开发中，可借鉴此模式：让LLM负责规划与决策，将具体执行交给轻量级编码或规则引擎，适合高频、预算敏感的线上迭代。

  - **利用视觉反馈闭环优化**：论文中模型直接使用视觉检查数据、mask和error overlay来定位问题并改进流水线。在电商场景（商品图像质检、广告素材审核），可让Agent直接观察输出图像、热力图或错误叠加图层，自主诊断并调整模型，减少人工介入。

  - **问题表述与空间分解是关键**：质量高度依赖problem formulation和spatial decomposition。在推荐/搜索任务中，将复杂问题（如选品策略、文案生成、创意优化）拆解为明确的子任务，并以结构化方式表述给Agent，能显著提升生成质量和稳定性。

  - **警惕数据偏移与噪声标签**：即使选对了专家模型家族，hidden shifts和noisy labels仍导致性能瓶颈。在生产环境中，应为Agent流水线加入数据质量监控和分布偏移检测模块，避免在漂移数据上盲目迭代。'
score: 7
source: arxiv-cs.CV
depth: abstract
---

**动机**：前沿模型直接做视觉推理在精度要求高的任务（如密集预测）上不可靠且成本高，因此转向研究其作为工程师自主构建专用视觉系统的能力。

**方法**：构建AutoCV-Bench，包含46个应用级CV问题，覆盖6个领域，每个任务配有计算预算和人类专家参考。评估4个前沿模型在两种模式下的表现：① Independent CV Agent，端到端独立完成开发；② CV Expert，指导固定coding agent执行开发。

**结果**：前沿模型平均超越coding agent基线并达到人类参考水平，但排名因设置而异：Claude Fable 5.2在独立代理中领先，Gemini 4 Neon在专家模式中最佳；委托模式将分数从68.9提升至69.5，token成本降低59%。75%的低性能运行选择了合适的专家模型家族，但最终质量取决于问题表述、视觉表示、空间分解和适应性；hidden shifts、noisy labels和训练多模型流水线仍是主要难点。模型还利用直接视觉检查数据、掩码和错误叠加来迭代优化流水线，展现了新角色：不是替代专用视觉模型，而是自主构建更好的模型。

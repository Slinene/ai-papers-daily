---
title: 'Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic
  Reasoning'
title_zh: 循环权重空间编程：LLM编写Transformer实现长程算法推理
authors:
- Abdelrahman Elsayed
- Ahmed Heakl
- Abdelrahman Shaker
- Fahad Khan
- Salman Khan
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence
arxiv_id: '2612.41432'
url: https://arxiv.org/abs/2612.41432
pdf_url: https://arxiv.org/pdf/2612.41432
published: '2026-12-23'
collected: '2026-12-26'
category: Reasoning
direction: LLM编写权重实现算法推理
tags:
- Looped Transformer
- Weight-space Programming
- Algorithmic Reasoning
- LLM-written weights
- OOD Generalization
one_liner: 让LLM将算法单步写入Transformer块权重，循环执行该块，在迷宫等任务上100%求解且极强泛化
practical_value: '- 可将LLM生成的算法步骤权重部署为轻量循环模块，用于实时性要求高的重复计算任务（如搜索结果重排的特征迭代、广告竞价中的重复出价策略），避免每次调用大模型。

  - 循环Transformer结构在长序列上具备O(1)步长复杂度，适合处理超长用户行为序列；可借鉴其「固定单步权重+循环迭代」思路，替代传统RNN或Transformer长程建模。

  - 利用LLM合成可解释的小型网络作为可靠基线，用于验证训练优化方法或解释性工具，适合搭建内部算法评测平台。

  - 对电商生成式推荐而言，可将LLM生成的小型Transformer作为召回/排序的轻量插件，嵌入到Agent流水线中处理确定性规则，降低token成本与延迟。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：LLM能描述算法但长程执行易出错；梯度下降训练循环Transformer在算法任务上失败，而传统训练模型泛化有限。

**方法关键点**：提出“循环权重空间编程”——让LLM直接编写一个Transformer block的权重，该block实现算法的一个原子步骤；推理时将该block循环重复N次，N由输入规模决定。权重由LLM一次性生成，无需梯度训练。

**结果**：在Maze-Hard基准上，20K参数的循环Transformer解决100%测试迷宫，而相同架构梯度下降解决0%；即使16倍宽、更多计算训练仍为0%。由于循环确定性单步，泛化至100,000×100,000迷宫。在8个额外基准上同样达到100%，每个任务仅需1-37美元token费用。

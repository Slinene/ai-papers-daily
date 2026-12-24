---
title: Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling
title_zh: 从 Agent 轨迹中做环境无关学习：瓶颈上采样方法
authors:
- Shuyao Xu
- Xinyu Zhu
- Wei-Lin Chen
- Zhepei Wei
- Rongcan Pei
- Kunjun Li
- Tongyan Hu
- Bryan Hooi
- Yu Meng
affiliations:
- University of Virginia
- National University of Singapore
- Stanford University
- University of California, Berkeley
arxiv_id: '2612.38896'
url: https://arxiv.org/abs/2612.38896
pdf_url: https://arxiv.org/pdf/2612.38896
published: '2026-12-22'
collected: '2026-12-24'
category: Agent
direction: 环境无关 Agent 后训练 · 瓶颈上采样
tags:
- Environment-Free Learning
- Context Distillation
- Agent Trajectories
- Bottleneck Upsampling
- Imitation Learning
- WebShop
one_liner: 提出 CDUP，定位任务中少数轨迹到达的瓶颈阶段并上采样其状态，在不增加数据与训练预算下大幅提升 agent 蒸馏效果
practical_value: '- **长链路任务日志训练**：电商搜索购买等任务可类比 WebShop 的多阶段链路（搜索→结果页→详情页→选择规格→下单）。统计日志中各阶段
  episode reach，找出第一个显著掉落的阶段，对之后的状态做固定比例上采样，能在保持总训练步数不变的前提下显著提升后半段转化能力。

  - **环境受限时的离线学习**：真实生产环境通常无法重放或成本极高，可直接用已收集轨迹做环境无关蒸馏。用强模型（如 GPT-5.6）做阶段分段与分类器，再对稀疏阶段上采样，不需要额外交互环境。

  - **重复采样优于 loss weighting**：消融显示，对瓶颈状态增加训练次数（repetition）比按次数加权 loss 更稳定。工程上实现更简单，且不需要改损失函数，只需调整采样权重。

  - **弱模型 self-teacher 也可用**：经验来自部署模型自身轨迹，无需外部强专家即可完成蒸馏；瓶颈上采样对 CD、OPCD 和外部专家 SFT 均有效，可复用到推荐/Agent
  的 prompt 精简与能力内化场景。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**

语言 agent 部署后留下大量轨迹，但主流后训练方法（RL、轨迹蒸馏）都要求重新进入环境交互。真实环境中环境可能私有、涉及真实用户或成本过高，无法重建或重放。因此 environment-free learning——仅从已有轨迹中提升 agent——成为关键问题。

自然做法是 relabel 轨迹：由 teacher 在每个状态给出“应该怎么做”，再用其监督训练。现有 context distillation（CD）和 on-policy context distillation（OPCD）用部署模型自身加上经验上下文作为 self-teacher，蒸馏到仅看普通 prompt 的学生模型。但作者发现收益在不同 benchmark 上极不均衡：ALFWorld 上 CD 几乎达到 in-context teacher 水平，WebShop 上却只恢复约三分之一，Llama-3.2-3B 几乎为零。

**方法关键点**

- 用 LM agent 对轨迹进行任务阶段切分，得到有序 stages，并给每个状态打阶段标签。
- 定义 episode reach：每个阶段被多少比例的 episode 到达。第一个 reach 低于阈值 η 的阶段称为“瓶颈”。
- CDUP 在固定总训练预算下，将瓶颈阶段及之后的状态按比例 κ 上采样，其他状态对应减少采样，不新增数据、不增加 optimizer updates。
- 方法对 CD、OPCD、外部 expert teacher 均适用，只改变每个状态被训练的次数。

**关键实验**

- 数据集：WebShop、ScienceWorld、ALFWorld，使用 Qwen2.5-3B 和 Llama-3.2-3B。
- 对比 baseline：CD、OPCD、in-context teacher、随机状态上采样对照、loss weighting 等。
- WebShop 上 CDUP 将 Llama-3.2-3B 成功率从 2.3% 提升到 18.8%，Qwen2.5-3B 从 7.8% 到 10.9%，task score 从 25.3% 到 40.4%。
- ScienceWorld 上 Llama-3.2-3B 成功率从 21.4% 升到 38.3%，Qwen2.5-3B 从 15.4% 升到 25.3%。
- 随机状态上采样对照与 CD 差距极小，说明增益来自选择正确的瓶颈状态，而非训练不均衡本身。

**最值得记住的一句话**

训练数据的状态分布决定了 agent 能学到哪一步；面向长链路任务，必须主动识别并上采样后期罕见状态，否则蒸馏策略会停在数据稀疏的瓶颈阶段。

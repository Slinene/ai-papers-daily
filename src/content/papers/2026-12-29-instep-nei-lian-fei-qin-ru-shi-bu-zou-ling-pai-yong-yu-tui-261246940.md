---
title: 'InStep: Inline Non-intrusive Step Token for Error Prediction'
title_zh: InStep：内联非侵入式步骤令牌用于推理错误预测
authors:
- Djalil Chikhi
- Amal Zouaq
affiliations:
- Polytechnique Montréal
- Mila - Quebec AI Institute
- LAMA-WeST Lab
arxiv_id: '2612.46940'
url: https://arxiv.org/abs/2612.46940
pdf_url: https://arxiv.org/pdf/2612.46940
published: '2026-12-29'
collected: '2026-12-30'
category: Reasoning
direction: 轻量探针预测CoT步骤错误
tags:
- Process Reward Model
- Probe
- Chain-of-Thought
- Error Prediction
- Lightweight
one_liner: 用0.31M参数轻量探针在冻结模型内逐步骤判断推理正确性，超越多款PRM
practical_value: '- 在 Agent 多步工具调用、推荐理由生成、自动选品推理链路中，可为每个步骤边界插入两个可训练 token，读取冻结底座 hidden
  state 输出步骤正确性分数，无需部署 7B 级 PRM，避免额外推理延迟和 GPU 资源占用。

  - 只训练 0.31M 参数、冻结主模型，适合线上快速灰度验证：可以在现有生成式推荐或 Agent 服务中旁路加入步骤打分，若分数低于阈值则提前终止或触发重试，控制长链路推理的失败风险。

  - 借鉴“步骤开始标记 token + 判断读取 token”的探针结构，用于监控推荐解释、搜索 query 改写等 CoT 中间步骤质量，低成本定位哪一步引入错误，便于后续迭代
  prompt 或策略。

  - 若业务已有生成式推荐结果但缺过程监督数据，可先用规则或弱标签训练该轻量探针做后验筛选，替代完整 PRM 做答案择优，在保持效果的同时显著降低推理成本。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：CoT 推理中一步错误会带偏整个链条，现有过程监督依赖单独的大参数 PRM，推理开销大且需完整轨迹；主模型自身的 hidden state 已包含步骤正确性信号，但未被直接利用。

**方法关键点**：InStep 是一个轻量探针，冻结原始推理模型，在每一步写入位置添加两个训练 token：一个标记步骤开始，另一个作为判定读出位置；从冻结模型的 hidden state 中读取该步骤是否正确的判定。总训练参数仅 0.31M，非侵入式且随写随判，无需等待完整轨迹。

**关键结果**：在 ReProbe 基准上，InStep 平均 PR-AUC 达到 0.652，超过所有对比探针和 PRM，而 ReProbe 参数是 InStep 的 26 倍但仅 0.604。截至轨迹首个错误前，与最强 7B PRM 持平；首个错误之后领先所有 PRM 和 ReProbe。在 ProcessBench 人类标签上接近最强 7B PRM。测试时答案择优效果与同 PRM 相当，但耗时大幅降低；在剔除不可靠轨迹时风险最低。

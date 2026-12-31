---
title: 'When a Load-Balancing Loss Rewards Dead Experts: Sharp Global Geometry of
  Switch Routing'
title_zh: 负载均衡损失奖励死专家：Switch 路由的全局几何
authors:
- Kehan Liu
- Zhaoyun Chen
- Jingxi Wu
- Xinqi Chen
- Xianquan Yan
affiliations:
- National University of Singapore
arxiv_id: '2612.49105'
url: https://arxiv.org/abs/2612.49105
pdf_url: https://arxiv.org/pdf/2612.49105
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: MoE 负载均衡损失全局几何
tags:
- MoE
- Switch Transformer
- load balancing
- auxiliary loss
- expert utilization
- LLM training
one_liner: 证明 Switch 辅助损失下确界约为 4/N，通过一半专家路由一半闲置实现，说明该损失不保证均衡利用
practical_value: '- 如果业务模型中用了 MoE（多专家 CTR/CVR、LLM 推荐生成、Agent 工具路由），不要只看 auxiliary
  load-balancing loss 是否接近 1；训练时同步统计每个专家的 hard token 分配频率和 unused expert 比例，尽早识别“半死”模式。

  - 可重新设计负载均衡正则：直接对 hard frequencies 做 entropy 或 max-min 约束，或显式拉低未使用专家的 soft mass，避免
  soft 分布掩盖 hard 路由失衡。

  - 对已上线 MoE 层扫描 normalized Switch loss，若低于 1 且存在 dead experts，说明计算容量浪费，可尝试裁剪未使用专家或调整路由温度/初始化以降低推理延迟。

  - 在 Agent 多智能体/工具选择场景，警惕 soft scoring 与 hard selection 不一致：如果 soft 概率给未选择专家较高分数，会误导后续蒸馏或日志分析，建议记录实际
  hard 路由分布而非仅 soft 概率。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

动机：MoE 通过 top-1 路由扩展容量，但负载均衡通常靠 Switch auxiliary loss \(L_{sw}=N\sum_i f_iP_i\) 正则，普遍认为其最小值 1 在均匀路由时取得。

方法关键点：作者理论证明 \(N\ge3\) 时 \(\inf L_{sw}=N/\lfloor(N+1)^2/4\rfloor\approx 4/N\)；达到下界时，约一半专家被均匀分配所有 token，另一半完全闲置，每个 token 的 soft 概率在分配专家与所有闲置专家上趋近均匀，且分配专家仍为唯一 top-1；证明 loss 趋近下界时 hard load 向量必接近该半死模式；并构造 top-k 路由后重归一化下 loss 下降但路由输出不变的案例。

关键结果：在 Switch Transformer、Qwen、DeepSeek、LLM-jp、Trinity、Marco 等发布模型的多层中观察到 normalized loss 低于 1，且部分模型伴随未使用专家仍保留高于均匀 soft mass；受控 LM 训练实验复现 loss<1 与 dead experts，并出现 hard-soft 负相关。结论：最小化该辅助损失并不保证专家利用均衡。

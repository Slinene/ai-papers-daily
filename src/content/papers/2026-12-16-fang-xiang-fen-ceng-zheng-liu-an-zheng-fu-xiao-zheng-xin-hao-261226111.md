---
title: 'Direction-Stratified Distillation: Directional Supervision and Gradient Concentration
  in On-Policy Distillation'
title_zh: 方向分层蒸馏：按正负校正信号分层保留 Top Token 的在线蒸馏
authors:
- Jian Xiong
- Jingbo Zhou
- Lemao Liu
- Dejing Dou
- Hua Wu
affiliations:
- Fudan University
- Baidu Inc.
- BEDI Cloud
arxiv_id: '2612.26111'
url: https://arxiv.org/abs/2612.26111
pdf_url: https://arxiv.org/pdf/2612.26111
published: '2026-12-16'
collected: '2026-12-17'
category: Training
direction: LLM 后训练 · 在线蒸馏
tags:
- On-Policy Distillation
- Token Selection
- Direction-Stratified Distillation
- Gradient SNR
- LLM Post-training
- Selective Supervision
one_liner: 提出按教师-学生 log 概率差的正负方向分层保留前 40% token，缓解全局排序偏负校正问题
practical_value: '- 在电商/广告/搜索 Agent 的 LLM 后训练中，如果使用 OPD 蒸馏 teacher LLM 对 agent trajectory、工具调用或解释生成的反馈，可以直接引入
  DSD：每个 rollout 计算 token 级校正信号 \(A_t=\log p_T-\log p_S\)，按正负符号分层后各自保留 top 40% 绝对差值最大的位置，用
  mask 后的平均 loss 替代全 token loss。工程上只需多一次 teacher logprob 与排序，成本低且可稳定提升复杂任务表现。

  - 不要全局按 \(|A_t|\) 排名做 token 选择：全局排名会系统性偏向负校正，放大“教师不看好 token”的权重，扭曲训练信号。对正负反馈天然不均衡的搜索/推荐生成场景，方向分层能保留正负校正的自然比例，更适合长文本与推理链路。

  - 40% 是论文反复验证的 sweet spot：过多 token 会导致 SNR 收益递减且可能损害平均指标；过少会丢掉与全量更新对齐的梯度分量。若自己的任务
  token 分布不同，可以以 0.4 为起点做小规模验证，但不要默认全 token 一定更稳。

  - 对 Agent 长轨迹蒸馏，可以借鉴其“只监督校正最强的中间 token，且正负分开选”的思路，避免平均化对已会 token 的奖励，也能减少训练计算量。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
OPD 用学生在线生成轨迹上的 token 级教师反馈训练学生，但全 token 均匀更新会稀释高价值信号。已有 TIP/TIDE 等选择方法的 token 选择主要依赖全局按 \(|A_t|\) 排名，作者发现这会使正负校正方向失衡：因为学生采样的 token 有非零 \(p_S\)，正校正幅度受上界约束；负校正可因教师概率趋近 0 而任意大。全局 top-k 会系统性多保留负校正，隐式改变训练目标中正/负信号的权重。

### 方法关键点
- 定义 token 校正信号 \(A_t = \log q_t(y_t) - \log p_t(y_t)\)，即 teacher-student logprob 差。
- 将每个 rollout 内 \(A_t>0\) 与 \(A_t<0\) 的 token 分别划入 \(I_+\)、\(I_-\)；\(A_t=0\) 剔除。
- 在各自分区按 \(|A_t|\) 排序，分别保留 top \(\rho\)；论文主实验固定 \(\rho=0.4\)。
- 对选中 token 用 sampled-token OPD 的 policy-gradient surrogate：\(\ell=-m_t\,\text{sg}[A_t]\log p_t(y_t)\)，对 batch 内选中位置取均值。
- 梯度分析显示：20% 保留会丢弃与全量更新方向对齐的明显梯度分量；40% 保留时剩余 token 梯度 norm ratio <0.05，投影 <0.02，SNR 接近饱和，再增加保留收益递减。

### 关键结果
在数学推理 1.5B 同尺寸蒸馏中，DSD 平均得分 35.22，vanilla OPD 为 33.24，相对提升 5.96%；TIDE 为 33.69，TIP 为 32.44，DSD 最强。14B→4B 数学中，DSD 为 22.46，vanilla OPD 为 22.06，提升 1.81%。代码生成中，Qwen3-14B 教师下 DSD 为 55.47，vanilla OPD 为 53.89，提升 2.93%；Coder-30B-A3B 教师下 DSD 为 55.79，vanilla OPD 为 54.73，提升 1.94%。消融显示 \(\rho=0.4\) 最优，且同样保留 40% 时方向分层排名优于全局排名：数学 35.22 vs 34.48，代码 55.47 vs 55.21。

### 最值得记住的一句话
Token 选择不能只看 \(|A_t|\) 的全局大小，而要同时控制保留比例和正负方向构成；保留 40% 且正负分开选，是在线蒸馏里低成本且稳定的 sweet spot。

---
title: Optimal Spend Perturbation for Campaign Budget Allocation
title_zh: 广告系列预算分配的最优支出扰动方法
authors:
- Eunseok Yang
- Gibeom Kwon
- Kyung-Min Kim
affiliations:
- NAVER Corporation
arxiv_id: '2612.38547'
url: https://arxiv.org/abs/2612.38547
pdf_url: https://arxiv.org/pdf/2612.38547
published: '2026-12-23'
collected: '2026-12-24'
category: Other
direction: 广告预算分配 · 受控随机扰动
tags:
- budget allocation
- exploration
- Thompson sampling
- controlled variance
- online advertising
- bandit
one_liner: 推导共享预算下零和支出扰动的最优方差，降低漂移场景 regret，并证明强先验下 TS 易过度探索
practical_value: '- 在广告/电商预算分配中，探索量不应只看 posterior spread 或 confidence width；可改用零和随机扰动，按局部曲率、噪声和记忆长度计算最优方差，避免
  TS 在强先验下过度探索。

  - OSP 无额外探索超参，只需 estimator 的 prior 和 memory，适合替换 CVP/UCB 的手调 dispersion/width；在
  drift 场景下可按天重算，便于上线。

  - 对每个 campaign 单独设扰动方差，并用 polygon inequality 保证零和可行性；先验已经很强的 campaign 可停止探索，把探索预算留给不确定性高的
  campaign。

  - 注意假设边界：无 drift 时 CE 移动本身提供信息，OSP 扰动可能不如 TS；强先验错位时可能不如 greedy。生产上要监控 drift 速度与先验质量。'
score: 8
source: arxiv-stat.ML
depth: full_pdf
---

**动机**

在线广告预算分配必须在线学习各 campaign 的点击/转化响应曲线，而这些曲线会随时间漂移。既要探索边际收益，又要控制探索造成的短期价值损失。现有 bandit 方法（TS/UCB/CVP）的探索量由置信宽度、后验散布或最小离散度控制，与探索的真实成本/收益脱节，导致过度或不足探索。

**方法关键点**

- 建模 campaign 响应为饱和 Hill 曲线 \(f_k(x)=\beta_k x/(x+\kappa_k)\)，参数带漂移；allocator 用 MAP 估计，按天衰减。  
- 提出 OSP：每天先求 certainty-equivalent 分配，再加零和随机扰动 \(r_t\)，扰动方差 \(V_k\) 是探索量。  
- 在局部二次损失、扰动为边际收益唯一信息源、估计精度可加的假设下，推导期望日损失 \(J(V)=\sum_k \frac{\bar\ell_k}{2}(v_k+\frac{1}{\eta_k+v_k})\)，其中 \(\bar V_k=\sigma_k/\sqrt{c_k\tilde c_k L}\)，\(\eta_k\) 是先验精度与探索获得精度之比。  
- 最优方差为 \(v_k=(1-\eta_k)_+\)，需满足多边形不等式；闭式/二分求解小凸问题。  
- 分析表明 TS 在对称账户中 \(v\) 是 \(v^2+\eta v-1=0\) 的正根，大于最优；强先验下 TS 损失可达最优 2 倍，甚至不如 greedy。

**关键实验**

模拟 16 个设置（漂移慢/快、K=3/5、噪声结构、先验宽/总体），每设置 320 个账户。在漂移响应曲线下，OSP 稳态 regret 为 2.34–3.45%，低于 TS 19–35%、低于 UCB 2–7%；TS 探索量为最优 5.3 倍，UCB 3.1 倍，OSP 1.0 倍。无漂移时 TS 比 OSP 好最多 0.12 点，说明假设边界。

**一句话**

“探索量应当由探索成本与信息收益的局部权衡决定，而不是由 posterior spread 或 confidence width 机械地决定。”

---
title: 'Weir: Elastic Serving of Test-Time Search under Quality-Aware SLOs'
title_zh: Weir：质量感知 SLO 下测试时搜索的弹性服务
authors:
- Sukmin Cho
- Seungjae Lim
- Sangjin Choi
- Hyunsu Ye
- Wooseok Gwak
- Sumin Lee
- Youngjin Kwon
arxiv_id: '2612.28028'
url: https://arxiv.org/abs/2612.28028
pdf_url: https://arxiv.org/pdf/2612.28028
published: '2026-12-17'
collected: '2026-12-19'
category: Reasoning
direction: LLM 测试时搜索弹性服务
tags:
- test-time search
- SLO
- serving
- budget adaptation
- LLM inference
- elasticity
one_liner: 一种随负载自适应调整每个搜索预算的服务层，不改搜索程序或引擎，提升SLO达标率
practical_value: '- 若业务中已有多候选生成+LLM judge 择优（如推荐理由、广告文案、query 改写）的 test-time 流程，可借鉴
  Weir 在高负载时按程序自身候选排名截断搜索预算，而不是固定 N 或全局降级，兼顾尾部延迟 SLO。

  - 用“保真度/答案变化比例”作为降级损失的上界，不需要对 judge 分数做校准或离线标注，工程实现薄、可插拔；适合快速复用到已有的搜索程序。

  - 对 Agent 多步推理或搜索式生成系统，可把每次生成+判断视为一个可独立调度的 unit，在请求量波动时按排名裁剪部分 unit，实现弹性 serving。

  - 质量感知 SLO 建模可参考：将正确性目标与截止时间绑定，以可接受准确率损失换资源，对推荐/广告生成服务的过载保护有直接启发。'
score: 7
source: huggingface-daily
depth: abstract
---

**动机**：测试时搜索通过大量生成+判断单元提升 LLM 答案准确率，但预算越大延迟越高；在质量感知 SLO（截止时间前给出正确答案）下，固定预算无法同时适应轻负载和重负载。现有系统忽略负载设定预算。

**方法关键点**：Weir 作为服务层，随负载变化动态调整每次搜索的预算，不改变搜索程序或推理引擎。高负载时按搜索程序自身对单元的排名削减预算，不使用 judge 分数作为价值，也不需离线标注校准。它用保真度（fidelity，服务答案分布与程序单独运行分布的 overlap）评估削减质量：只有答案偏离程序自身分布时才可能变错，因此 SLO 损失最多等于答案变化比例。

**关键结果**：在 4 个搜索程序、6 个 policy-judge 对上，Weir 的 SLO 达标率最高可达现有系统的 2 倍，并支持现有系统不支持的搜索程序；在时变负载下，比事后最佳固定预算高 1.7 个百分点（95% CI: 0.0-3.3）；当每请求工作量变化时，增益 2.2 个百分点（95% CI: 0.6-3.7）。

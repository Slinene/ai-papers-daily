---
title: 'Big Agent is Watching You: An Empirical Study of Things That Should Probably
  Not Work'
title_zh: 大 Agent 正在注视你：一项“本不该成功”之事的实证研究
authors:
- Xilin Xia
- Qianzhen Chen
- Tianfu Wang
- Zhezheng Hao
- Ziyan Liu
- Lixin Liu
- Heying Chen
- Yiyang Lu
- Haochen Luo
- Zishen Meng
affiliations:
- University of Science and Technology of China
arxiv_id: '2612.39025'
url: https://arxiv.org/abs/2612.39025
pdf_url: https://arxiv.org/pdf/2612.39025
published: '2026-12-22'
collected: '2026-12-27'
category: Eval
direction: 通用编码 Agent 侧信道推断评测
tags:
- Benchmark
- Coding Agent
- Side-channel Inference
- LLM
- GPT-6.3 Astra
- Eval
one_liner: 构建 BenchImpossible 基准，评估通用编码 Agent 从侧信道推断隐藏信息，GPT-6.3 Astra 平均通过率 77.2%
practical_value: '- 评估 Agent 能力时，采用“多任务、多次尝试、全对才得分”的通过率设计，可以暴露模型在真实多变场景下的稳定性；电商/广告
  Agent 上线前可参考 60 任务 × 3 次尝试的回归测试方式。

  - 论文证明通用编码 Agent 能自主从非直接数据（如 Wi-Fi 读数、token timing）设计反演方法，启发在推荐/广告场景中让 Agent 直接消费原始行为序列（曝光/点击/停留/下滑速度）而非仅依赖人工特征，可能挖掘出新信号。

  - “即使被拒绝的答案也含信息”提示：生成式推荐/搜索中，模型的次优输出或未通过校验的候选并非全无价值，可以做日志挖掘或蒸馏，提取隐式用户状态。

  - 侧信道推断涉及隐私，电商/广告业务落地前需通过差分隐私、on-device 推理或数据最小化规避合规风险。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：传统侧信道信息提取依赖专家，不同传感器/数据源方法不通用；能否用一个通用编码 Agent 从观测数据自动推断隐藏信息？

方法关键点：构建 BenchImpossible，包含 60 个推断任务，覆盖五个真实场景（办公室/车间、家庭/旅行、网络/数据、设备/计算、AI 服务）。每个任务给定观测数据和单个用户提示，Agent 需自行设计并实现恢复隐藏信息的方法。评估 15 个 agent 配置，每个任务三次尝试，共 180 次试验。

关键结果数字：GPT-6.3 Astra 平均通过率 77.2%，解决 60 个任务中至少 51 个；GPT-6.2 Sol 73.3%，Opus 5.5 61.1%，Gemini 4 Neon 57.8%；在家庭 occupancy 任务中，尽管零学分，所有 7 个被审计提交仍正确识别至少 46/48 小时。结论：数据没变，观察者变了——通用 Agent 大幅降低侧信道利用门槛。

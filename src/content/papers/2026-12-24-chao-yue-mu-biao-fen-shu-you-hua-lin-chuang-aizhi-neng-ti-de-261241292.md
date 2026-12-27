---
title: 'Beyond target-score optimization: safety-gated recursive self-improvement
  of clinical AI agents'
title_zh: 超越目标分数优化：临床AI智能体的安全门控递归自改进
authors:
- Suyang Xi
- Songtao Hu
- Shansong Wang
- Mojtaba Safari
- Mingzhe Hu
- Qiyi Xie
- Chenxi Yang
- Luke del Balzo
- Zhaolin Chen
- Xiaofeng Yang
affiliations:
- The University of Chicago
- University of Pennsylvania
- Vanderbilt University
- Emory University
- Monash University
arxiv_id: '2612.41292'
url: https://arxiv.org/abs/2612.41292
pdf_url: https://arxiv.org/pdf/2612.41292
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent 递归自改进与安全评估
tags:
- Recursive self-improvement
- Safety gates
- Meta-agent
- Program repair
- Lineage search
one_liner: 提出 ClinEvolve，在沙箱中递归修复临床决策程序并以安全门控接受变更，不只看目标分数
practical_value: '- 将推荐/Agent策略修改视为程序补丁，上线前用 held-out 数据上的安全门控（如差评率、退款率、违规率）决策接受/拒绝，而非仅看
  CTR/CVR 主指标，避免修一处坏一片。

  - 保留策略版本存档并做 lineage-guided search：选择迭代版本时依据其后代收益而非当前分数，可跳出贪心局部最优，适合自动调参、自动 prompt
  优化场景。

  - 评估自我改进的修复程序是否通用：删掉所有业务特定优化后，仅保留元策略，测试其对新品类/新场景的修复能力，判断沉淀的是通用能力还是临时补丁。

  - 小样本反馈也能跨域泛化：论文用 64 名患者反馈改进的修复器在未见疾病上仍优于原始，提示电商领域可用少量失败工单/差评样本迭代修复策略。'
score: 6
source: arxiv-cs.AI
depth: abstract
---

**动机**：递归自改进让 AI agent 改写自身程序和生成改写的程序，但临床决策中修正一个决策可能破坏其他决策；目标分数上升无法说明编辑过程真正进步，还是补丁堆砌。

**方法关键点**：ClinEvolve 使用沙箱元智能体从观察到的失败中修复可执行临床决策程序，同时改写自己的修复程序；每次变更只有通过预先设定的安全门（held-out 患者）才被接受；保留版本存档，使用 lineage-guided search 按后代增益选择版本，而非仅依赖当前版本分数。

**关键结果**：在 2400 例急腹症患者上，治疗指南错误从 32.6% 降至 23.3%，新错误患者比例 10.1% 接近未修改 agent 重跑变异性 9.7%；去掉安全门和版本存档虽获得更大目标增益，但新错误比例几乎翻倍；删除所有演化后的任务程序后，自我修改的修复器仍使新 agent 错误降低 10.5 个百分点，原始修复器为 7.3 个百分点，优势在不同模型骨架上保留；用 64 名患者反馈自我改进的修复器在未见疾病上优于原始；lineage-guided search 优于贪心搜索；两个修复器均在独立 EHR 环境提升任务成功率。结论：临床自改进应关注每次编辑破坏什么、编辑过程本身是否改进，而非仅目标分数增益。

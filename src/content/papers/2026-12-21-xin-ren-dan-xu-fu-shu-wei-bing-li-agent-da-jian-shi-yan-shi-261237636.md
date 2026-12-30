---
title: 'Trust, but Countersign: Building the Laboratory Around Pathology Agents'
title_zh: 信任但需副署：为病理 Agent 搭建实验室审计环境
authors:
- Wenhao Zhang
- Zhongliang Zhou
- Yi Ping
- Shiyuan Zhang
- Pinqiao Wang
- Lehan Yang
- Tianlong Wang
- Yiqing Yang
- Daiqing Qi
- John Kang
affiliations:
- University of Virginia
- Merck
arxiv_id: '2612.37636'
url: https://arxiv.org/abs/2612.37636
pdf_url: https://arxiv.org/pdf/2612.37636
published: '2026-12-21'
collected: '2026-12-30'
category: Agent
direction: Agent 过程审计与独立验证
tags:
- Agent Verification
- Process Audit
- False Negative
- Whole-slide Images
- Countersign
- LLM Judge Bias
one_liner: 提出 Countersign 外部审计框架，通过记录视野并强制复审降低病理 Agent 假阴性误判
practical_value: '- 对 Agent 输出的「无推荐/无风险/无结果」等负向结论，落实过程证据链：记录其实际查看的字段、商品、文档或切片区域，不采信模型“已全面检查”的自我声明，尤其防止
  LLM 评审被话术误导。

  - 引入独立于业务 Agent 的副署/校验器：由外部 harness 控制检查顺序、强制高置信度区域复审，并将不一致返回主 Agent 复核，相当于给高风险否定判断加一道审批流。

  - 用交换性假设下的置信上界约束“假阴性/误放行”率，可在电商风控、广告合规、审核等场景对 Agent 决策做统计兜底，提前评估最坏情况风险。

  - 构建类似 SlideTwin 的调用轨迹数字孪生，记录每次视野/工具调用用于离线回归与审计，能有效暴露 Agent 的覆盖不足与偷懒行为。'
score: 6
source: huggingface-daily
depth: abstract
---

#### 动机
病理 Agent 发现转移灶时可以指出病灶，但报告“无转移”时，其可信度取决于搜索是否彻底。现有基准只对最终答案打分，过程检查也易被模型话术误导：在固定搜索记录下，加入“已完成全面筛查”的声明后，15 个可评估 LLM 评审中有 12 个给错误答案平均打出更高分。

#### 方法关键点
- **SlideTwin 环境**：记录 Agent 收到的每一个视野，发现 19 个系统中正确阴性答案仅覆盖组织中位 1.6% 的区域，说明负向决策存在覆盖不足。
- **Countersign 框架**：独立于具体 Agent 的外部审计层，控制调查顺序、对标记字段进行高倍镜复查，并将不一致返回 Agent 重新审阅。角色上采用“Agent 签字、实验室副署”的分工设计。
- **统计保证**：在可交换性假设下，对含宏转移切片给出 95% 置信上界，任何 Agent 策略的假阴性认证率不超过 3.8%。

#### 关键结果
在 CAMELYON17 上，Countersign 将 12 个 Agent 的平均平衡准确率从 49.3% 提升至 63.7%；在 8 个 slide VQA 基准上，56 个配对比较中 49 个获得提升。

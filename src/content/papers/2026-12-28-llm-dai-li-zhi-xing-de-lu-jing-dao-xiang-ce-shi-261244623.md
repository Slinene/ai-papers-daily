---
title: Where Should This Agent Go? Path-Directed Testing for LLM Agent Execution
title_zh: LLM 代理执行的路径导向测试
authors:
- Jincheng Wang
- Min Zheng
affiliations:
- Ant Group
arxiv_id: '2612.44623'
url: https://arxiv.org/abs/2612.44623
pdf_url: https://arxiv.org/pdf/2612.44623
published: '2026-12-28'
collected: '2026-12-29'
category: Eval
direction: LLM Agent 路径导向测试
tags:
- Agent Testing
- Control-Flow Graph
- Z3
- Test Oracle
- Directive Following
one_liner: 构建 ACFG，用 Z3 求解分支约束合成 prompt，三裁判 oracle 分离路径偏差与执行违规，目标路径触发率提升 30.2%
practical_value: '- 将自然语言指令（SOP、系统提示词）编译为 agent control-flow graph（ACFG），作为测试与回归的“可执行规格”，可复用到电商客服、退款、合规等
  Agent 工作流，避免依赖人工整理测试用例。

  - 用 Z3 对目标路径的联合分支约束求解，自动生成能触发特定分支的用户 prompt；可借鉴到广告投放 Agent 或搜索推荐 Agent 的异常分支测试，自动覆盖边界条件而非只测
  happy path。

  - 执行后被动对齐 trace 到完整 ACFG，用“对齐辅助的三裁判 oracle”区分路径偏差、执行违规、生成问题和环境限制；在业务中能更快定位是模型走错分支还是动作本身违规。

  - 对政策关键控制点（身份验证、过期请求、人工升级）设置定向测试，可提升关键政策的召回率；结果提示执行违规常常发生在“路径对齐”之后，需要同时审计路径与动作合规。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**  
企业用自然语言指令（技能、系统提示、SOP）治理 Agent 工作流，但验证特定条件路径困难：指令非结构化，trace 需同时审计路径遵循和规则合规。人工测试集无法覆盖 policy-critical 分支。

**方法关键点**  
在已有 agent control-flow graph（ACFG）编译基础上，将任意目标路径建模为有序分支决策序列；用 Z3 求解联合守卫条件，合成能触发该路径的具体用户 prompt。执行后，对完整 ACFG 进行被动 trace 对齐，使用对齐辅助的三裁判 oracle 将结果分为通过、路径偏差、执行违规、生成问题和环境限制五类。

**关键结果**  
在 269 条指令、4,808 次运行、两个 harness、四个 LLM 上，宏观目标产出率从 58.0% 提升到 88.2%，绝对提升 +30.2%；发现 Agent 故障数量为基线的 2.07 倍，共暴露 727 个故障运行；其中 56.5% 的执行违规发生在已对齐的路径上，说明仅检查路径对齐不够，还需审计动作合规。

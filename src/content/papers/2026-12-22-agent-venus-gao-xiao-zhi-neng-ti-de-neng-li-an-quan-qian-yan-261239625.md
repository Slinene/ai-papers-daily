---
title: 'Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic
  Intelligence'
title_zh: Agent-Venus：高效智能体的能力-安全前沿模型
authors:
- Venus Team
- Weizhi Chen
- Sunhao Dai
- Yong Deng
- Jigang Ding
- Changlong Gao
- Xuanang Gao
- Zhangxuan Gu
- Yuan Guo
- Weitong Huang
affiliations:
- Ant Group
arxiv_id: '2612.39625'
url: https://arxiv.org/abs/2612.39625
pdf_url: https://arxiv.org/pdf/2612.39625
published: '2026-12-22'
collected: '2026-12-24'
category: Agent
direction: Agent 能力-安全联合训练
tags:
- Agent
- MoE
- Safety Alignment
- Post-Training
- Data Curation
- Long-Context
one_liner: 通过三引擎递归自改进与三阶段后训练，构建 6B/3B 激活参数的紧凑 MoE 智能体，在能力与安全上超过大参数基线
practical_value: '- 可借鉴 tri-engine RSI 闭环：把数据构造变成由当前 policy 反馈驱动的迭代，区分 recurring failures（改任务变体补能力）和
  costly successes（固定任务压 token/turn/tool call）。电商 Agent 中可用失败 case 自动生成可验证任务，成功但冗长的轨迹单独做效率优化。

  - 安全数据用 counterfactual matched controls：同一 base task 分别改 intent/evidence/permission，生成
  clean/risk/authorized 三变体。对商品上下架、价格修改、广告投放审批等高风险工具调用场景尤其适用，能训练模型在完成正常任务同时不越权。

  - turn-level loss masking 值得直接迁移：保留失败工具调用和错误上下文，只 mask 掉不可靠 action，监督后续纠错。适合长链路导购/售后
  Agent，避免因局部错误丢弃带恢复信号的轨迹。

  - Safety Annealing 的 1:15 safety-to-replay token ratio 很实用：安全微调阶段用少量能力轨迹 replay，既能防遗忘、防过度拒答，又能守住风险边界，适合内容安全与工具权限对齐。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**：LLM agent 在真实环境执行长程任务时，能力与安全存在根本张力：强能力不保证安全执行，安全对齐又常带来 over-refusal 和能力回退。外部 guardrail 无法替代模型内部判断，需要在紧凑模型上同时内化执行能力与工具/内容安全边界。

**方法**：
- 提出 Agent-Venus 系列 MoE 模型：125B 总参数/6B 激活、35B 总参数/3B 激活，覆盖工具调用、终端文件、浏览器搜索、电脑操作四类执行域。
- 能力侧用三引擎递归自改进：Environment Engine 将 recurring failures 转化为可验证任务变体；Harness Engine 优化交互编排、批量工具调用与收集期提示；Curation Engine 做流程审计与 action-level loss masking，保留失败调用作上下文但排除不可靠动作，并用 Pareto 选择压缩 token/turn/tool call。
- 安全侧复用同一环境和三引擎，建立 Unified Safety Capability Taxonomy，对同一任务做 intent/evidence/permission 三类 counterfactual controls，构造 clean/risk/authorized 变体；联合验证 utility 与 safety，区分 exposure、attempt、effect。
- 训练采用三阶段 post-training：Mid-Training 跨域注入 + early safety exposure；SFT 用 turn-level loss masking；Safety Annealing 以 1:15 safety-to-replay token ratio 做紧凑安全退火，防遗忘和过度拒答。附带 256K 多模态训练栈和 Venus Kernels。

**结果**：20 个能力 benchmark 中 125BA6B 在 18 个上超过所有基线，35BA3B 平均超过 GLM-5.3-Flash 和 Hy4-Flash；在 16 个 matched-harness benchmark 上相对 backbone 降 token，最多 61.7%；安全上两个模型在 10-benchmark agentic behavioral safety aggregate 领先所有基线，AA Safety Index 相对 backbone 提升 17.0/15.5 分。

**值得记住**：真正的 agent 安全不是拒绝，而是在相同可执行环境里用 counterfactual controls 划分 intent/evidence/permission 边界，并通过 turn-level masking 和 1:15 safety annealing 同时保住能力与安全。

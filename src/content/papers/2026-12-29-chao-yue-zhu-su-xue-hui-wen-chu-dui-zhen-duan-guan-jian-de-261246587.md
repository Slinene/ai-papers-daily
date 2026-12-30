---
title: 'Beyond the Chief Complaint: Learning to Ask What Matters for Diagnosis'
title_zh: 超越主诉：学会问出对诊断关键的问题
authors:
- Xuhui Zheng
affiliations:
- Ant Group
arxiv_id: '2612.46587'
url: https://arxiv.org/abs/2612.46587
pdf_url: https://arxiv.org/pdf/2612.46587
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: 多轮 Agent 提问与信用分配
tags:
- GRPO
- turn-weighted credit assignment
- multi-turn agent
- reward decomposition
- medical QA
- LLM
one_liner: 提出按轮次加权的 GRPO，分离提问、覆盖和最终建议打分，训练多轮问诊模型提升下游诊断准确率
practical_value: '- 多轮交互不要用整体 reward 直接训练所有轮次：可借鉴把中间提问、信息覆盖、最终建议分开打分，再用按轮次加权的 advantage
  做梯度更新，避免关键提问被后续差回复平均惩罚。

  - 导购/客服 Agent 可以先训练“提问策略”，用固定下游推荐模型评测询问带来的增量；这样隔离“会不会问”和“会不会用信息”，比端到端耦合更稳定。

  - 缺少真实多轮交互数据时，可像论文一样搭建模拟用户与商品/内容知识库，构造 offline 多轮评测；尤其适合验证偏好澄清、属性补全等询问策略。

  - 如果已有固定推荐器，可在其上游加一个可插拔的“信息获取模块”，只优化提问策略、不改下游模型，也能提升最终推荐效果。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

**动机**：医疗诊前 AI 问诊中，最终建议质量高度依赖是否问到关键症状，但只对最终建议打分无法区分“问题问得好”和“信息用得好”。标准 GRPO 把序列共享 advantage 平均分配，可能把有用提问和差建议一起惩罚，缺乏对中间提问的细粒度信用分配。

**方法**：在 PreVisit-Core 和 MIMIC-IV 上构建模拟患者，限制在检查前可报告症状；用两个固定 reader 模型在相同轮数下基于历史做出诊断，并分别对每个问题质量、话题覆盖和最终建议打分。提出 turn-weighted GRPO，用每一轮的得分缩放共享 advantage，让信用更准确地对齐到具体提问轮次。训练紧凑模型与多个专有基线对比。

**结果**：在两个数据集上，模型在诊断方向以及综合评估和转诊得分上超过专有基线；在主 judge 下，加入 turn weights 对 interviewer 自身与出院诊断的一致性影响很小，但生成的历史让两个 reader 的一致性提高 5.49–12.45 分/100 分。说明模型学会提问后，可以提升它自己不做出的最终诊断。作者已发布测试集、模拟器、评分工具、模型权重及训练推理代码。

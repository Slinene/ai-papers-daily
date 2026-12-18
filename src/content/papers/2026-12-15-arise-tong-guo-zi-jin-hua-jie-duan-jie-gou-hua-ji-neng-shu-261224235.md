---
title: 'ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill
  Tree'
title_zh: ARISE：通过自进化阶段结构化技能树预演机器人动作
authors:
- Mu Huang
- Yubin Hu
- Liangjun Xing
- Kerui Ren
- Tao Lu
- Bo Dai
- Yinghao Xu
affiliations:
- Fudan University
- Robbyant, Ant Group
- Shanghai Jiao Tong University
- Brown University
- University of Hong Kong
arxiv_id: '2612.24235'
url: https://arxiv.org/abs/2612.24235
pdf_url: https://arxiv.org/pdf/2612.24235
published: '2026-12-15'
collected: '2026-12-18'
category: Agent
direction: Agent 动作预演 · 离线递归自改进
tags:
- VLM
- Agent
- Self-Improvement
- Skill Tree
- Robotics
- Action Rehearsal
one_liner: 提出动作预演机制与阶段结构化技能树，结合离线递归自改进，显著提升冻结机器人策略成功率
practical_value: '- 对不可逆/高风险动作（下单、发券、消息推送）在真正执行前增加 VLM rehearsal：结合截图和结构化字段评估业务后果，先
  critique 再发布，可减少误操作。

  - 用阶段化技能树替代扁平 prompt：把任务拆成可复用 stage module，标注“检查什么 / 怎么改 / 何时完成”，降低 prompt 长度和跨任务冗余。

  - 离线 RSI：从线上日志或失败 case 归因到具体 stage，将反复出现的修正沉淀成共享模块，只保留验证通过的 revision，可实现无需在线 RL
  的持续自改进。

  - 技能树与具体 action source 解耦，能零样本迁移到新模型/新策略；在推荐或营销链路中可复用同一套检查与修正模块，替换底层生成模型。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：现有 agentic manipulation 系统将 VLM 用于高层规划和失败恢复，但执行仍受不精确动作提案瓶颈影响，可能造成不可逆失败，事后干预不够。

方法关键点：ARISE 在执行前用 VLM 检查每个 TCP trajectory；结合图像与按需 3D 点查询，评估动作的预期物理后果，决定直接执行或修正。为引导预演，将自然语言指令组织为 stage-structured skill tree，跨任务共享物理 stage module，明确检查什么、如何修正、何时完成。ARISE 从 logged rollouts 通过离线 recursive self-improvement 自动构建和演进技能树：把失败归因到因果 stage，合并反复纠错为共享模块，并选择性验证 revision 后再保留。

关键结果：三轮 RSI 后，frozen π0.5 在 RoboTwin 2.0 Hard 上提升 17.4 pp 至 94.2%；InternW0-Δ 在 RoboDojo 上提升 34.1 pp 至 58.1%；技能树词数仅为平铺 per-task prompt 的 42%。零样本迁移到未见动作源时，LingBot-VLA2 达 96.0%，GPT-6.2 在真实 Franka FR3 上从 3/10 提升至 10/10。

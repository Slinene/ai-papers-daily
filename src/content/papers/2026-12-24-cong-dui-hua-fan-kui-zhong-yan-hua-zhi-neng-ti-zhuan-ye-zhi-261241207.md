---
title: Evolving Agent Expertise from Conversational Feedback
title_zh: 从对话反馈中演化智能体专业知识
authors:
- Changyue Wang
- Runzhong Qiao
- Qingyao Ai
- Mo Yu
- Blaze Chen
- Weihang Su
- Min Zhang
- Yiqun Liu
affiliations:
- Tsinghua University
- Tencent Hunyuan
arxiv_id: '2612.41207'
url: https://arxiv.org/abs/2612.41207
pdf_url: https://arxiv.org/pdf/2612.41207
published: '2026-12-24'
collected: '2026-12-25'
category: Agent
direction: Agent 技能与知识协同演化
tags:
- LLM Agents
- Skill Evolution
- Memory
- Conversational Feedback
- Knowledge Base
one_liner: SkillWeave 联合演化技能库、证据知识库与技能适用条件，无奖励对话反馈下超越八类基线
practical_value: '- 电商/客服/导购 Agent 中，用户自然语言反馈（“不要推太贵的”“上次说过偏好”）可直接作为学习信号，无需人工奖励。技能文档应同时记录“怎么做”和“Avoid
  when”负面触发，避免把技能误用到相邻任务；BM25 检索技能目录时排除负面触发文本，防止错误召回。

  - 分批 + 聚类聚合稀疏反馈：单条反馈内容片面，工程上可按 embedding 增量聚类，设定最小样本数（如 nmin=5）才写/改技能；这比逐条建技能更稳、更省算力。消融显示不聚类技能数从
  8 变 36 但分数下降 2.2，单主题模糊边界损失更大（-5.1）。

  - 推理用 progressive disclosure：先放技能摘要目录，按需展开完整方法体，节省上下文；同时加入长度校准（根据历史响应 p75/p90 压缩过长输出）可改善用户体验与
  LLM judge 评分，适用于商品描述、智能客服回复生成。

  - 构建私有证据知识库：用 BM25 从 Wikipedia/业务知识库检索证据，LLM 反思后只写入有支撑的事实条目，避免噪声；在线增量更新（用当前技能响应产生新反馈再更新）可继续提升，本实验三个域分别提高
  1.7~3.1 点。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

部署的 LLM agent 累积大量对话日志，用户反馈隐含改进信号，但信号弱且混杂：单条反馈只覆盖任务部分、可能指向流程/事实/适用性错误，且没有成功 oracle。现有 memory 系统只存事实不提炼流程，skill-evolution 只提炼流程但丢弃事实、不学何时不适用。SkillWeave 旨在从这类无奖励日志中同时吸收三类教训。

方法关键点：维护两个存储——技能库（含任务描述、方法体、负面触发、知识检索指令、长度分位数）和证据知识库（从 Wikipedia 等证据重写为自包含事实）。日志分批（b=50）处理：每批先做知识积累（BM25 检索证据、LLM 反思写入），再做增量聚类（embedding 相似度阈值 θ=0.15），再做自适应主题提取（簇内相似度 σhigh=0.7，否则分解不超过 3 个主题），最后每个至少 nmin=5 条案例的主题生成或重写技能。推理时 progressive disclosure：BM25 检索 top-5 技能目录，目录含“Avoid when”摘要，负面触发不参与 BM25 打分；按需再查知识库；长度超 p90 压缩至 p75。

关键实验：在 MemoryBench 三领域和 ExpertLongBench 上，使用 DeepSeek-V4-Flash、Qwen3.5-27B、Gemini-Flash。MemoryBench 平均分 SkillWeave 分别为 64.5/63.9/69.0，均超过最高基线（SimpleMem 60.0/60.5/65.1）；Legal 和 Open 提升最大（DS 上 Legal 50.1 vs Base 39.5，Open 74.6 vs 64.7）。ExpertLongBench 也全部提升（DS +2.1、Qwen +12.9、Gemini +1.3）。消融显示去掉聚类、主题细分、KB、负面触发、长度校准均有害，硬性负面过滤最伤（-6.9）。构建成本 $1.60/2.3h，显著低于 AutoSkill 32.8h 和 SkillOpt $15.61。在线累积进一步超过离线（Legal 51.8 vs 50.1）。

最值得记住的一句话：技能既要存“怎么做”，也要存“何时不要用”，并让事实与流程协同积累，才能在没有奖励信号的情况下持续提升 agent。

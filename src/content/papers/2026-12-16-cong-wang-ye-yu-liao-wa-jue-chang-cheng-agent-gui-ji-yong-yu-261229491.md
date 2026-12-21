---
title: 'Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora
  for Mid-Training'
title_zh: 从网页语料挖掘长程 Agent 轨迹用于 LLM 中期训练
authors:
- Weize Liu
- Yunhao Wang
- Zongxia Li
- Chen Qian
- Chengcheng Xu
- Jiangtao Guan
- Feng Zhang
affiliations:
- Tencent Hy Team
arxiv_id: '2612.29491'
url: https://arxiv.org/abs/2612.29491
pdf_url: https://arxiv.org/pdf/2612.29491
published: '2026-12-16'
collected: '2026-12-21'
category: Agent
direction: Agent 轨迹挖掘 · 长程 mid-training
tags:
- Agent Trajectories
- Mid-training
- Long-context
- Data Synthesis
- Tool Use
- Web Corpora
one_liner: 用自然网页语料构建并扩展 10.6B 长程 Agent 轨迹，中期训练显著提升长程记忆与工具调用
practical_value: '- **把真实业务语料转成 Agent 训练数据时，可以照搬三阶段筛选**：先用 LLM 按 procedurality、actionability、observability、decision
  density、trajectory convertibility、knowledge quality 打分并设结构天花板，只保留高分记录；再编译成 ReAct
  轨迹；最后用独立 judge 审计每个 observation 是否像机器输出，避免把“人类叙述”当工具返回喂给模型。电商/客服/运维日志、工单、论坛都适用。

  - **AnchorStretch 是训练长程记忆的高性价比 trick**：不必造新环境，只需在已有轨迹中找到“早期前提→后续依赖步骤”，中间插入语义相似的完整轨迹作为干扰，就能把依赖距离拉到
  227K。电商 Agent 可构造“用户早期偏好→大量相似商品浏览→最终决策”的长会话，强制模型在干扰中记住早期约束。

  - **ArtifactStitch 适合多任务会话训练**：用共享文件/工具/环境兼容性构图，把相关短轨迹拼成 multi-task session，让模型学会区分任务边界并复用上下文。对应电商售后场景：同一用户先比价、再下单、再售后，共享订单/商品上下文。

  - **训练位置比 SFT 更靠前更有效**：这些轨迹放在 mid-training 阶段，用标准 next-token objective、不 mask loss，等预算替换官方长数据即可稳定提升
  tool calling 与 long-horizon memory；如果公司已有 mid-training 阶段，可直接把挖掘的 agent 轨迹混入，而不是等
  SFT 才加。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**  
长程 Agent 轨迹通常依赖人工可执行环境合成，成本高、领域窄。自然网页论坛、issue、notebook 和终端日志中已经隐含多步问题解决过程，只是缺少显式的 ReAct 形式。因此可以从网页语料中挖掘并扩展出长程监督信号，作为环境合成的补充。

**方法关键点**  
第一阶段：对 317.4M 网页记录计算 Agentic Readiness Score（六维评分 + 结构天花板），保留 6.68M 种子；用 GLM-5.2 编译成 ReAct 轨迹，再用独立 judge 审计每个 observation 是否像机器输出，最终得到 1.15M 条 / 1.90B tokens 的 SeedTraj。  
第二阶段：两个算子扩展短轨迹。AnchorStretch 识别轨迹内早前提和依赖它的后续步骤，插入语义相似的完整轨迹作为干扰，将依赖距离从约 1.6K tokens 拉伸至 52K/109K/227K；ArtifactStitch 通过共享 artifact 和兼容工作环境构图，把相关轨迹拼成多任务会话。总数据扩展至 10.6B tokens。

**关键实验与结果**  
在 Olmo-3-7B/32B 上做 mid-training，固定预算对比 Olmo 3 long data。7B 模型 Instruct SFT 下八个基准平均 +4.7 点，Think SFT +9.9 点；32B 分别 +3.4/+5.8 点。AnchorStretch 使 LongMemEval 在 Instruct/Think 分别 +9.8/+8.1 点；ArtifactStitch 对 τ2-bench 多轮交互增益最大；五个通用能力基准保持不降。

最值得记住的一句话：自然网页语料中隐含真实 agent 交互证据，先做机器输出形式的严格审计，再通过 dependency stretching 和 shared-artifact composition 扩展成 227K 级长程训练数据，即可在 mid-training 阶段稳定提升 agent 的长程记忆与工具调用。

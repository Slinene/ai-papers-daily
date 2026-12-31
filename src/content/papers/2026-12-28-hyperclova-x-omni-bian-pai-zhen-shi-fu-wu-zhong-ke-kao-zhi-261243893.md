---
title: 'HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World
  Services'
title_zh: HyperCLOVA X OMNI：编排真实服务中可靠智能体
authors:
- NAVER CLOUD HyperCLOVA X Team
affiliations:
- NAVER CLOUD
arxiv_id: '2612.43893'
url: https://arxiv.org/abs/2612.43893
pdf_url: https://arxiv.org/pdf/2612.43893
published: '2026-12-28'
collected: '2026-12-31'
category: Agent
direction: 多模态MoE Agent · 工具调用与编排
tags:
- Multimodal Agent
- Mixture-of-Experts
- Tool Use
- Web Agents
- Weight-Space Programming
- On-device Agent
one_liner: 多模态MoE智能体以最低成本完成88.3%韩国真实网站任务，并用harness提升策略遵循
practical_value: '- 成本控制：vision-based 截图 + MoE + 跨步骤缓存 vision encoder 输出，单任务成本显著低于商用模型；电商/RPA
  Agent 可优先评估截图作为 state 表示，并在多轮动作间复用视觉编码 cache。

  - 可控性：仅 prompt 里写政策不够，需在 harness 行动前把请求事实先陈述给模型，并允许系统拦截不可逆最后一步；对库存、优惠券、预约等共享资源 Agent，建议模型+harness
  双保险。

  - 长输入/长视频：用工具检索定位目标 moment 比直接读帧或读全文好得多（34.1 vs 9.0 IoU）；推荐/搜索中的长商品详情、直播回放、用户会话可将“全文读取”改为“检索-放大/定位”式工具调用。

  - 决策延迟：Edge Decisions 不生成文本，直接在两次 forward 中读取所有候选点/选项概率，并用 self-check 决定是否高分辨率重看；适合边缘端
  UI 点击、实时推荐触发等低延迟决策场景。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**
真实服务中的 Agent 需要在韩国真实网站等环境中既好用、便宜又可控；单靠任务完成率不够，资源占用和遵守运营方策略同样关键，且单个 Agent 无法处理长视频、多摄像头、多无人机等大任务。

**方法关键点**
- 多模态 MoE 语言模型 + 自研 vision/audio encoder，输入 text/image/video/audio，输出 text/tool calls。
- 统一工具接口涵盖浏览器动作、视觉工具、搜索/代码/图像生成、Worker 调用，支持一个 Head 指挥多级 Worker。
- 后训练分五阶段：4T token 多模态预训练、统一 SFT、DPO、可验证奖励 RL、六教师 MOPD；最后做权重平均与 weight-space programming 两个定向修复。
- 控制不只靠 prompt：harness 在行动前陈述请求事实，最后一步不可逆动作可拦截。
- Edge Decisions 不写文本，直接在两次前向中读取坐标或选项概率，自检不确定再高分辨率看一次。

**关键实验**
- K-OnlineWebArena：692 个任务/24 个韩国真实网站，仅从截图完成 88.3%，距最佳商用 API 3.9 分；单任务成本 0.46 美分，六模型中最低。
- 10/12 韩语基准和 6/10 tool-use 基准在同类开源模型中最高；策略遵循从 34.4% 提升到 47.2%。
- 长视频中用工具搜索定位 moment 的 mean IoU 34.1 vs 直接读帧 9.0；多无人机搜索加上层协调后 10 次成功 6 次，飞行员单独 0 次。
- 训练效率 MFU 从 14.3% 提升到 31.2%。

**一句话**
便宜、可控的 Agent 不只靠模型，关键是 vision-based cost caching、工具化长输入检索和模型+harness 双层策略约束。

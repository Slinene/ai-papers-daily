---
title: Self-Induced Livelock in LLM Agent Harnesses
title_zh: LLM Agent Harness 中的自诱导活锁
authors:
- Xin Xu
- Yuxiang Liu
- Yang Liu
- Jiayu Lu
affiliations:
- Carnegie Mellon University
- San Francisco State University
arxiv_id: '2612.29384'
url: https://arxiv.org/abs/2612.29384
pdf_url: https://arxiv.org/pdf/2612.29384
published: '2026-12-17'
collected: '2026-12-19'
category: Agent
direction: Agent harness 上下文压缩活锁检测
tags:
- LLM Agent
- Context Compaction
- Livelock
- Harness
- Tool Calling
- Model-Based Testing
one_liner: 揭示并复现上下文压缩引发的自诱导活锁，提出基于工具调用模式的检测器，可减少86.8%-99.8%循环token
practical_value: '- 在电商/广告场景的长会话 Agent（如商品信息采集、用户问题排查、文案生成）中，启用上下文压缩时需预估并预留足够空间容纳关键工具输出；可通过校准运行设定
  compaction 阈值高于所需上下文大小。

  - 实现轻量级活锁防护：监控“未见过的工具调用”或“工具名+参数”的新组合，若连续出现多个新组合却无实质进展，强制停止或重置会话，避免 token 浪费（论文中转发
  token 减少 86.8%-99.8%）。

  - 对线上 Agent 故障日志用 LLM 辅助分类，识别 loop-related issue 并跟踪占比变化，为调整 loop limits 或 harness
  参数提供依据。

  - 复现/定位 harness 级 liveness 问题时，可用确定性脚本替代模型做 model-based testing，快速验证修改效果。'
score: 7
source: arxiv-cs.AI
depth: abstract
---

**动机**：LLM coding agent 的 harness 为缩短对话上下文，会把较早消息替换为摘要。压缩可能丢弃模型需要的文件，导致模型重新读取该文件，触发新的压缩，形成循环。这种循环即便用一个“读取缺失文件、文件齐全即行动”的确定性脚本替换模型仍会陷入，作者称之为自诱导活锁。

**方法关键点**：分析活锁条件——当摘要中“已完成步骤”列表空间不足以容纳下一步时发生。通过校准运行测量请求大小，从 harness 代码和请求大小预测哪些配置会让脚本无法完成，预测结果在 62 个测试中命中 60 个。提出运行时监控器：检测“未见过的工具调用”或“工具+参数”的新组合。

**关键结果**：在六个开源 harness 中复现循环；持有 out-of-sample 设置下，监控器停止全部 48 个脚本化循环，并让 48 个对照运行正常完成；与未防护相比，循环期间转发 token 减少 86.8%–99.8%。在 pi harness 中调整 compaction 阈值，GPT-5-mini 在低于参考值时 11/40 次循环，高于参考值时 0/40 循环。跨 20 个 harness 的 issue 报告分类显示 loop-related 占比从 2025Q1 到 2026Q3 翻倍以上。

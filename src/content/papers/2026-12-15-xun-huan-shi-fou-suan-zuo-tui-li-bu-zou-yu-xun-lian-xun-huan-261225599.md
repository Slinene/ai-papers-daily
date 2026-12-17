---
title: Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained
  Looped Language Models
title_zh: 循环是否算作推理步骤？预训练循环语言模型中循环的本质
authors:
- Siqi Zhu
- Zhanyang Jin
- Suozhi Huang
- Jiaxuan You
affiliations:
- University of Illinois Urbana Champaign
- Princeton University
arxiv_id: '2612.25599'
url: https://arxiv.org/abs/2612.25599
pdf_url: https://arxiv.org/pdf/2612.25599
published: '2026-12-15'
collected: '2026-12-17'
category: Reasoning
direction: 循环语言模型推理机制分析
tags:
- looped language models
- recurrence
- test-time compute
- speculative decoding
- KV cache
- reasoning
one_liner: 发现循环通常细化而非改变预测，推理增益饱和，且早期循环预测稳定可加速解码
practical_value: '- 若使用循环 transformer 作为推理引擎，循环次数不必远超默认值：推理精度在默认循环数附近饱和，继续加循环收益递减。在需要控制计算预算时，优先扩展显式
  CoT 长度往往比增加循环更划算，这与电商 Agent 规划、query 改写等场景中「用更少 token 完成推理」的需求契合。

  - 利用循环模型早期循环预测稳定这一特性，可部署 speculative decoding：用前几个循环的输出草拟 token，再验证，能有效降低生成延迟，适合实时推荐或搜索对话接口的
  LLM 推理服务。

  - 跨循环共享 KV cache 可显著提高内存限制下的吞吐量。在部署循环 LLM 时，可针对不同循环步复用 KV，减少显存占用，对大规模在线推理有直接工程收益。

  - 当推理长度受限（例如产品描述生成、push 文案选择等要求简洁输出）时，循环计算能补偿短 CoT 的精度损失，允许模型生成更少 token 而不牺牲精度，为可控生成长度提供依据。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：Looped language models 通过重复应用共享 Transformer 块扩展测试时计算，近期研究显示更多循环可提升推理精度并缩短显式 CoT，但每个循环到底计算什么尚不清楚。本文系统分析预训练循环语言模型中的循环是否对应逐步推理。

方法关键点：检查多个开放权重模型在每个循环后的 next-token 预测和隐藏状态；对隐藏状态进行干预；将循环行为分类为「保持 top token 并提高概率」或「替换 top token」；分析隐藏状态的收敛、漂移、循环模式；对比扩展 CoT 与增加循环在匹配计算量下的推理精度；探索基于早期循环的 speculative decoding 和跨循环 KV 共享。

关键结果数字：后期循环更常细化现有预测而非改变它——在所有模型上，42% 到 68% 的生成 token 保持 top-ranked token 并提高其概率，仅 3% 到 22% 替换 top token；推理精度增益在默认循环数附近饱和；最可能 token 稳定，无论隐藏状态收敛、漂移或循环；后期循环仍构建后续 token 的表示，非循环模型在早期层构建；匹配计算时，扩展 CoT 对推理精度的提升超过增加循环；循环在推理长度受限时仍有效，并允许更少 token 输出而不损失精度；早期循环的预测稳定性支持 speculative decoding 降低延迟，跨循环 KV 共享在内存限制下提高吞吐量。

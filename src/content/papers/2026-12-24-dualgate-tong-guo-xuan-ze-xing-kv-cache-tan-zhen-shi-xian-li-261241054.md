---
title: 'DualGate: Early Stopping for Reasoning Language Models via Selective KV Cache
  Probing'
title_zh: DualGate：通过选择性 KV Cache 探针实现推理语言模型的提前停止
authors:
- Deyu Kong
- Ping Yu
affiliations:
- State Key Laboratory for Novel Software Technology at Nanjing University
- School of Computer Science, Nanjing University
arxiv_id: '2612.41054'
url: https://arxiv.org/abs/2612.41054
pdf_url: https://arxiv.org/pdf/2612.41054
published: '2026-12-24'
collected: '2026-12-25'
category: Reasoning
direction: 推理模型早期停止与推理效率优化
tags:
- Early Stopping
- KV Cache
- Reasoning LLM
- Overthinking
- Inference Efficiency
- Probe
one_liner: 分离冗余检测与正确性预测，通过选择性 KV cache 探针实现无试解码的提前停止，节省大量 tokens 并保持精度
practical_value: '- 在线推理服务中，若用 LLM 做 query 分析、推荐解释或多步 Agent 决策，可借鉴 DualGate 的冗余检测信号（representation
  drift、KV norm、page-level cache similarity）作为提前停止条件，替代固定 token budget，在长尾复杂任务上更灵活省成本。

  - 将停止判断拆成两个阶段：先用轻量无学习信号检测冗余，只有出现持续冗余时才激活学习型探针预测正确性。这种级联门控设计可减少额外推理开销，适合高并发在线系统。

  - 探针采用 read-only 方式查询 full-attention 层的 KV cache，不改变生成状态，避免试解码和状态回滚，集成到现有推理引擎更简单，尤其适合
  hybrid recurrent 架构的部署。

  - 对广告/推荐中的多轮 LLM agent，可以监控中间表示的收敛性，当模型开始重复或 drift 很小时提前结束思考，降低首 token 延迟和总成本，同时保留修正错误的机会。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**
推理模型常出现“过度思考”：答案稳定后仍继续生成大量思考 token。在 Qwen3.5-9B 上，GSM8K 79.4%、MATH-500 83.0% 的思考 token 出现在答案稳定之后，AIME 94.6% 的轨迹在 8192 token 上限内未自然结束。但收敛不代表正确，而通过生成 trial answer 判断是否停止又会带来额外解码开销，在混合递归架构中状态恢复复杂。

**方法关键点**
DualGate 将冗余检测与正确性预测解耦，通过选择性 KV cache 探针实现提前停止。第一道门监控三个信号：representation drift、relative KV norm、page-level cache similarity，检测持续性冗余。只有第一道门确认模型进入冗余状态后，第二道门才激活一个学习的 read-only 探针，查询 full-attention 层的 KV cache 预测“现在停止是否能得到正确答案”。两道门都同意才终止推理，全程无需 trial decoding，也无需状态回滚。

**关键结果**
在 Qwen3.5-9B 离线回放中（按完成轨迹长度子采样 checkpoints），三探针组合在 GSM8K 节省 72.1% 总 token、MATH-500 节省 43.1%、AIME 节省 13.8%，配对 95% 准确率差值下界在每个基准上均优于 -1 个百分点。在 16 对问题的 live 测试（2K cap）上获得 1.59× 加速。

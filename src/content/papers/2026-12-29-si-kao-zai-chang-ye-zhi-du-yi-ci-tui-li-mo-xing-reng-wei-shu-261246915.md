---
title: 'Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input'
title_zh: 思考再长，也只读一次：推理模型仍为输入规模付出代价
authors:
- Jiwei Fang
- Zhirui Fang
- Xiu Li
affiliations:
- Tsinghua University
- Nanyang Technological University
arxiv_id: '2612.46915'
url: https://arxiv.org/abs/2612.46915
pdf_url: https://arxiv.org/pdf/2612.46915
published: '2026-12-29'
collected: '2026-12-30'
category: Reasoning
direction: 推理模型长上下文 KV 缓存刷新
tags:
- reasoning models
- KV cache
- multi-hop QA
- attention dilution
- stateful refresh
- in-loop refresh
one_liner: 推理模型冻结输入 KV cache，候选数量增加导致多跳准确率大幅下降，少量刷新即可修复
practical_value: '- 在电商搜索/推荐 Agent 的多跳查询理解中，不要把过多候选商品/事实一次性放进 prompt。候选数量（而非文本总长度）会稀释注意力，导致推理模型误读。先做粗召回/压缩，把候选数控制在几十量级，必要时再二次补入。

  - 如果系统基于长文档/多商品做多跳推理，可借鉴“有状态刷新”：在模型推理过程中检测被引用的少量候选行（例如商品标题、属性），仅对这些行做 KV 重算/刷新，保持缓存规模不变，修复误读。比重新
  prefill 全 prompt 便宜。

  - 原地覆盖 KV 没有后缀重放效果很差（3.1% vs 86.6%），说明刷新时必须连同相关文本的重放/因果上下文一起更新。工程实现若做动态注入，不要只改单个
  token 的 KV，要重算相关片段。

  - 多跳检索场景可复用稀疏段落修复路由：用冻结的检索头定位需要补充的段落，无需实体匹配，降低全量重排成本，适合商品知识多跳回答。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：推理模型在解码过程中只 prefill 一次输入 KV cache，后续数千 token 的思维链无法更新早期检索到的信息，导致多跳事实问答中新增候选事实会显著降低准确率。

**方法关键点**：在四个推理模型上测试多跳 QA，通过控制长度和位置区分候选数量与长度影响；用注意力归因和高斯标度律揭示背景稀释；提出对 trace 中提到的 0.23% 行刷新所有层 KV，实现有状态刷新；扩展到 Wikipedia/MuSiQue，利用冻结检索头路由稀疏段落修复。

**关键结果**：增加候选事实使多跳准确率下降 10.4-24.0 个百分点；控制长度/位置恢复 9.4-15.9 点，说明候选数量是主因。仅刷新 0.23% 行修复 86.6% 误读，零缓存增长；原地覆盖只有 3.1%。训练无关在线探针表明外部修补受限，推动原生 in-loop refresh。

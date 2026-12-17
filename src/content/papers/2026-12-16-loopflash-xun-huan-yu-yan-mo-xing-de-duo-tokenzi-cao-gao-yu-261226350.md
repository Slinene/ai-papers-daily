---
title: 'LoopFlash: Multi-Token Self-Drafting and History Reuse for Looped Language
  Models'
title_zh: LoopFlash：循环语言模型的多Token自草稿与历史复用
authors:
- Wenshuai Yao
- Yuannuo Feng
- Yizhe Chen
- Wenyong Zhou
affiliations:
- Peking University
- Beihang University
- The University of Hong Kong
arxiv_id: '2612.26350'
url: https://arxiv.org/abs/2612.26350
pdf_url: https://arxiv.org/pdf/2612.26350
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 推理加速 · 自投机解码
tags:
- Looped Transformer
- speculative decoding
- multi-token prediction
- LoRA
- history reuse
- decoding acceleration
one_liner: 利用浅层循环自投机解码和请求历史复用，实现循环Transformer解码提速2.03-2.51倍
practical_value: '- 面向电商/Agent场景的LLM服务降本：若线上模型使用循环Transformer结构，可直接采用自投机解码思路——让模型在浅层循环并行草稿多个后续token，冻结完整模型做验证，有效降低用户感知延迟（生成推荐理由、广告文案、对话回复等长文本场景）。

  - 历史重复侦测与缓存复用：电商客服、搜索引导等场景用户输入或对话后缀经常重复，可维护一个请求历史缓存，当检测到当前后缀与之前重复时，直接复制其后续延续作为草稿，跳过模型计算，大幅提高吞吐（论文中CopyLoop等方法已有验证）。

  - 轻量LoRA提升草稿接受率：在草稿阶段仅对临时噪声位置应用可训练的LoRA适配器，训练成本低且不改变主模型；实验显示接受率从无LoRA的5.6%提升到42.6%，可借鉴此trick对自有草稿模型做轻量微调，提升投机解码有效性。

  - 草稿长度与吞吐权衡：论文对比了多种草稿生成方法在不同tokens per loop下的吞吐表现，实际部署时可根据硬件特性选择合适草稿长度（例如在较高tokens
  per loop时LoopFlash优势明显），而非一味追求更多草稿token。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**
Looped Transformers通过重复应用同一组层来增加有效深度，但生成时每个token必须完成所有循环才能开始下一个，导致延迟随循环数线性增长。多token预测能隐藏解码延迟，但早期预测错误会传播至后续所有token。

**方法关键点**
LoopFlash是一种自投机解码器：仅在临时噪声位置应用训练好的低秩适配器（LoRA），使目标模型自身的浅层循环能够并行预测多个未来token；当检测到当前后缀在请求历史中出现过时，直接复制其之前的延续作为草稿。冻结的目标模型在完整深度对两类草稿进行验证。

**关键结果**
在Ouro-1.4B上，无历史匹配时浅层草稿在7个额外token中平均正确预测4.56个连续token。在五个模型和五个基准上，LoopFlash相对贪婪自回归解码的几何平均加速为5.56–13.24倍，相对双提案LoopSpec加速2.03–2.51倍。

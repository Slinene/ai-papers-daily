---
title: 'CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand
  Tokens in 16 Steps'
title_zh: CDLM-Solver：连续扩散语言模型16步生成千token
authors:
- Mingzhi Zhang
- Weijian Luo
- Tianyang Hu
- Jun S. Liu
affiliations:
- Polyadic Research Group
- School of Mathematical Sciences, Peking University
- Dots Studio, Xiaohongshu
- SAGA Lab, The Chinese University of Hong Kong, Shenzhen
- Department of Statistics and Data Science, Tsinghua University
arxiv_id: '2612.41338'
url: https://arxiv.org/abs/2612.41338
pdf_url: https://arxiv.org/pdf/2612.41338
published: '2026-12-24'
collected: '2026-12-25'
category: LLM
direction: 连续扩散语言模型 · 少步采样
tags:
- Continuous Diffusion
- Language Model
- Training-free Sampler
- Few-step Generation
- Parallel Text Generation
- Flow ODE
one_liner: 提出无需训练的采样器CDLM-Solver，通过外推预测变化强化位置间反馈，仅16次函数评估生成1024 token且质量更优
practical_value: '- 若业务中使用连续扩散语言模型做长文本生成（商品描述、推荐理由、营销文案、Agent对话回复），可直接替换原生概率流ODE采样为CDLM-Solver，NFE从1024降至16，推理速度提升45倍，同时生成困惑度减半以上，适合在线低延迟场景。

  - 借鉴“外推预测变化、强化位置间反馈”的思路，在生成式推荐或组合推荐中显式建模item/token间兼容性约束：例如生成一组搭配商品或首图文案时，通过类似反馈机制抑制不兼容组合，提升整体一致性。

  - 噪声区间调度思想：不必均匀分配去噪步数，先测量不同噪声水平下位置间影响力，找出关键去噪区间并将计算预算集中于此，该策略可迁移至其他扩散模型（embedding生成、图像生成）用于降本增效。

  - 方法训练无关，可直接应用于已训练好的模型，无需额外微调，工程落地成本低，适合快速验证和迭代。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：连续扩散语言模型(CDLMs)支持并行文本生成，但推理时概率流ODE采样即使积分精确，也可能因模型低估token间依赖而产生不兼容的token组合，且通常需要大量函数评估(NFE)。

**方法关键点**：CDLM-Solver是一个无需训练的采样器，通过外推模型预测变化，强化位置间的反馈。在双token模型中验证了该反馈机制能利用已学依赖：当模型未决时，反馈会增强对兼容token对的偏好，同时削弱不匹配token对。进一步通过测量位置间的影响力，识别出噪声水平的窄范围，将网络评估集中在该区间，实现少步生成。

**关键结果**：在LangFlow-OpenWebText上，CDLM-Solver仅用16次NFE生成1024 token的段落，相比1024步原生采样快45倍，且生成困惑度减半以上（在高within-sample entropy条件下）。LLM盲评在OpenWebText和LM1B上均优于原生采样。该方法还可迁移到FLM和两个内部CDLM模型。

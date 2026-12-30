---
title: 'Before Words: Path Signatures for Pre-Generation Error Prediction in Language
  Models'
title_zh: 词前：用路径签名在生成前预测语言模型错误
authors:
- Muhammad Saif
- Saad Bin Ather
- Ali Hassan Khan
- Maryam Bashir
- Hajra Waheed
affiliations:
- FAST-NUCES, Lahore, Pakistan
arxiv_id: '2612.46864'
url: https://arxiv.org/abs/2612.46864
pdf_url: https://arxiv.org/pdf/2612.46864
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 预生成错误预测 · Path Signatures
tags:
- Path Signatures
- Pre-Generation Error Prediction
- Probing
- Uncertainty Estimation
- LLM
one_liner: 用路径签名建模prompt最后token隐藏状态在层间的演化，单次前向预测LLM回答错误风险
practical_value: '- 在电商/Agent对话推荐中，可在LLM生成商品推荐理由、广告文案或回答前，用轻量探针估计错误风险；风险高时直接触发RAG检索证据或回退到规则模板，避免输出错误商品信息。

  - 路径签名显式编码隐藏状态随层变化的顺序与交互，比只取最后层或平均池化更有判别力；该特征可用小型分类器实现单次前向在线风险控制，几乎不增加推理延迟。

  - 对搜索/推荐query理解与改写，可先判断模型对用户意图把握不足，高风险时转人工或缓存热门query，降低bad case。

  - 方法模型无关，迁移成本低；实际落地只需提取最后token路径签名，插件式部署在现有LLM服务之前。'
score: 6
source: arxiv-cs.CL
depth: abstract
---

动机：问答/Agent系统需要在生成前决定是否检索证据、延迟响应或降低置信度。现有方法往往需要先采样生成或仅池化各层隐藏状态，忽略层间变化的顺序与交互。

方法关键点：对prompt最后token的隐藏状态在transformer各层之间的更新序列建模为一条路径，使用路径签名（path signatures）提取不同阶段变化之间的交互特征；小型分类器基于这些特征预测最终答案是否正确。整个过程只需一次前向传播，解码前即可得到风险估计。

关键结果：在3个语言模型和3个closed-book QA数据集上，9个实验设置中AUROC均超过最强baseline，平均提升0.0124。分析表明路径信息比仅用最终隐藏状态（端点）包含更多预测信号，说明内部表示随层演化的过程对预生成错误预测有用。

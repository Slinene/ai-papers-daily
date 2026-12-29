---
title: A Few Advantage Signs Can Make or Break On-Policy Distillation
title_zh: 少数优势符号决定 On-Policy 蒸馏的成败
authors:
- Yanquan Chen
- Kangzhi Zhang
- Bingxiang He
- Yufei Chen
- Mingyu Pei
- Zhangtai Wu
- Ran He
- Jinrui Jiang
- Xuanwang Zhang
- Weihao Chen
affiliations:
- Nanjing University
- Tsinghua University
arxiv_id: '2612.44503'
url: https://arxiv.org/abs/2612.44503
pdf_url: https://arxiv.org/pdf/2612.44503
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: On-policy 蒸馏 · 符号掩码
tags:
- On-Policy Distillation
- Advantage Signs
- Knowledge Distillation
- RL
- Masking
one_liner: 发现 OPD 失败源于少数关键位置优势符号不匹配，掩码这些更新即可恢复甚至提升性能
practical_value: '- 在电商/广告/搜索场景用大模型蒸馏（如生成式推荐、query 改写、广告文案生成）时，不要只按教师模型的 benchmark
  分数选型；应监控优势符号分布，若蒸馏效果差，优先检查梯度幅度最大的 token 上教师与学生符号是否冲突。

  - 工程上可复用“关键位置 = 优势幅度前 20% token”的选择方式，且无需全量参考：学生自身早期 RL checkpoint 即可作为掩码参考，400
  步（约 9% RL）已能恢复近一半掩码收益，大幅降低对齐成本。

  - 掩码少量 token（约 9%）就能带来显著提升，可作为轻量蒸馏后处理或在线学习中的保护机制，避免强教师带来的负迁移；实现上只需在 OPD 更新时将优势设为
  0，无需修改教师或学生架构。

  - 论文结论“符号比幅度更重要”提示可以简化 token 级优势为二值信号（+1/-1/0），在保证效果的同时降低计算和存储开销，适合线上推荐/搜索模型的高频迭代。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

## 动机
在 on-policy distillation（OPD）中，常见做法是选择更强的教师模型来蒸馏学生，但多个域和模型家族中发现更强教师反而导致更差的学生表现，有时甚至退化。理解这一机制很重要：盲目换弱教师不解决根本问题，强教师可能提供了关键但被掩盖的监督。

## 方法关键点
- 将 token 级优势 A_t 分解为符号 s_t 与幅度 m_t，设置所有非零幅度为常数几乎不影响教师间差距，而交换符号会交换 OPD 结果，说明符号是主要因素。
- OPD 对随机符号翻转表现鲁棒，多数域翻转近一半符号仍有提升，但保留优势幅度前 20% 的关键位置符号（其余翻转 80%）即可保留几乎所有收益。
- 有效与无效教师在这些关键位置符号不匹配占所有 token 的 8.75%，关键位置内 43.77%。替换这些不匹配符号关闭近 90% 性能差距；直接掩码这些更新可将失败运行转化为大幅提升。
- 掩码使 OPD 参数更新更接近 RL 更新方向，Pearson r=0.979 的相关性说明对齐 RL 与性能高度相关。
- 无需最终 RL 模型，学生早期 RL checkpoint（如 400 步，约 9% 训练）可作参考掩码，1400 步恢复 97% 掩码收益；从早期 checkpoint 开始 OPD 并掩码与 RL 变化相反的更新可进一步提升。

## 关键实验
在数学、代码、指令跟随、工具使用四个域和 Qwen、OLMo 两个模型家族验证：强弱教师平均得分差 3.55pp 但学生提升仅 0.27pp vs 10.34pp。数学上掩码关键不匹配更新使 Macro Avg@16 从 41.9% 升至 55.7%；替换不匹配符号升至 58.4%，接近有效教师 60.3%。代码和指令域同样有提升。

## 一句话记住
优势符号在关键位置的不匹配是强教师 OPD 失败的隐藏原因，少量掩码即可对齐 RL 并恢复性能。

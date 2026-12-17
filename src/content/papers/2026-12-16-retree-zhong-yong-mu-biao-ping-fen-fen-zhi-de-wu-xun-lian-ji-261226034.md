---
title: 'ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding
  to Accelerate LLM Inference'
title_zh: ReTree：重用目标评分分支的无训练投机解码加速 LLM 推理
authors:
- Yongji Long
- Jintao Li
- Hanlin Xu
- Shijun Liang
- Yaojie Zhang
- Chengjun Zhan
- Fengyu Sun
- Yun Li
affiliations:
- University of Electronic Science and Technology of China
- Shenzhen Institute for Advanced Study, UESTC
- HiSilicon (Shanghai) Technologies CO., LTD
- Biomedical Engineering, Michigan State University
- i4AI Ltd
arxiv_id: '2612.26034'
url: https://arxiv.org/abs/2612.26034
pdf_url: https://arxiv.org/pdf/2612.26034
published: '2026-12-16'
collected: '2026-12-17'
category: LLM
direction: LLM 推理加速 · 投机解码
tags:
- speculative decoding
- tree verification
- LLM inference
- training-free
- sibling recovery
one_liner: 无训练投机解码器，在树验证不匹配时复用目标已评分旁支，提升解码速度和接受长度
practical_value: '- 如果线上已使用 tree-based speculative decoding（如 Medusa/EAGLE 等），可在 verifier
  的 mismatch 处加入兄弟节点复用逻辑：只改验证循环，无需重新训练 draft model，直接提高平均接受长度和吞吐。

  - 在固定 tree budget 下，用 request-local path prior 替代全局静态统计来分配候选节点，可以更好适应电商/搜索场景中不同用户
  session 和 query 分布的动态变化。

  - stop-token guard 这个工程 trick 值得抄：恢复分支时防止 EOS 提前终止污染后续生成，对商品描述、push 文案等需要完整输出的 LLM
  服务尤其有用。

  - 方法 training-free、改动小，可与现有推理框架（vLLM/TGI）的 tree attention 结合，适合快速 A/B 验证，不增加训练成本。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

## 动机
投机解码通过低成本 draft tokens 和并行验证加速 LLM 推理。树式验证中，一旦当前节点的子节点不包含目标模型选择的 token，精确验证就会停止，但其他兄弟节点及其已被评分的后代就被浪费了。

## 方法关键点
- ReTree 是无训练解码器：在 mismatch 处检查候选 token 与目标 token 相同出现的历史频率，比较当前节点的目标概率，并应用 stop-token guard 防止错误恢复。
- 若某个兄弟节点存在目标支持，则在该节点继续验证，复用原始 logits 和已评分子树，不额外增加 tree budget。
- 引入 request-local path prior：根据请求局部的路径先验指导候选分配，替代全局统计，更适合动态在线流量。
- 恢复策略仅在验证阶段生效，不修改 draft model，无训练开销。

## 关键结果
- 温度 0、16 节点树预算下，在 Qwen3-4B 和 Qwen3-8B 的七个任务上平均，ReTree 比 DDTree 解码速度提升 9.3–10.5%，平均接受长度提升 11.8–12.9%。
- 在 400 个 held-out MATH-500 问题上，贪婪精度与 DDTree 接近。
- 在 Qwen3-4B 上，相对 DominoTree 的速度优势随着树预算增大更明显。
- 消融实验显示 sibling recovery 带来明显速度增益。

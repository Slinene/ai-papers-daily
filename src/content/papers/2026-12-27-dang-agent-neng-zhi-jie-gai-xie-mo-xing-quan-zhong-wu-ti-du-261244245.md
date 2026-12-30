---
title: When Agents Can Rewrite Model Weights
title_zh: 当 Agent 能直接改写模型权重：无梯度行为控制与训练修复
authors:
- Yutao Sun
- Yue Xu
- Mingshuai Chen
- Tiancheng Zhao
affiliations:
- Zhejiang University
- Zhejiang Key Laboratory of Digital-Intelligence Service Technology
- ShanghaiTech University
- MaxLoop AI
- Binjiang Institute of Zhejiang University
arxiv_id: '2612.44245'
url: https://arxiv.org/abs/2612.44245
pdf_url: https://arxiv.org/pdf/2612.44245
published: '2026-12-27'
collected: '2026-12-30'
category: Training
direction: Agent 无梯度权重编辑与训练干预
tags:
- Weight-Space Programming
- Agent
- Model Editing
- RL Repair
- Training
- Gradient-Free
one_liner: 系统复现与评测显示，Agent 无梯度编辑权重并非仅修 bug，可在行为控制、RL 故障修复、能力扩展上随 editor 迭代显著增强
practical_value: '- 训练过程中出现重复、早停、collapse 等故障时，可让强 agent 诊断 checkpoint 并直接低秩编辑权重，避免
  rollback 丢失新学会的样本；单行 EOS row 编辑修复重复回答，保留 96.6% 新增正确，参数量仅约 1k，比 LoRA/全量微调更外科手术。

  - 需要将合规/安全规则硬编码进模型时，可让 agent 做低秩权重编辑替代 prompt 或 LoRA；但必须显式增加副作用检查（数学精度、良性拒识率），GPT-6.3
  无提示规则遵守 95.6%、H2 攻击拒识 100%。

  - 构建决策/分类模型时，agent 直接编辑权重在 in-distribution 上可超过 prompt 并接近 LoRA，且 ECE 更低；跨分布可能退化，需加
  OOD 保留约束。

  - 模型推理加速与多模态扩展：允许 agent 修改架构，将 dense FFN 转 50% 稀疏 MoE，实现 1.17x 解码加速且精度接近；冻结主干，agent
  设计跨模态 adapter，零梯度接入视觉/语音达到 0.556 CIDEr / 22.5 WER。'
score: 8
source: huggingface-daily
depth: full_pdf
---

动机：Takehi et al. (2026) 报告 agent 无梯度编辑 Qwen3.5-0.8B 权重使 MATH-500 从 7.9% 升至 48.1%，但本文复现发现关闭 thinking 并重试截断样本后，原模型也能到 50.0%，接近编辑模型 51.1%，说明大部分增益来自生成行为修复而非新推理。这引发中心问题：weight-space programming (WSP) 是否仅是一次性 bug 修补？作者在 Qwen3.5 上设计匹配编辑会话，系统比较 GPT-5.6/6/6.3 与 Gemini。

方法关键点：
- 隔离推理变量：固定 chat template、greedy decoding、thinking disabled，避免生成策略变化掩盖权重效应。
- 匹配协议：各 editor 相同 brief、checkpoint、时间预算、无梯度约束；排除 backprop/Adam/LoRA，允许 forward、激活检查、线性代数、写张量；离线确定性脚本重建并验证 hidden tests。
- 任务覆盖：规则注入、选择性拒识、RL checkpoint 修复与保留、决策模型、稀疏 MoE、多模态 adapter。

关键结果：
- 行为控制：GPT-5.6 → GPT-6 → GPT-6.3 五规则无提示遵守率 12.6% → 68.7% → 95.6%（LoRA 74.0/80.5）；GPT-6.3 对 unseen H2 攻击拒识 100%，但 XSTest 良性拒识升至 28.0%。
- RL 修复：平均恢复率 18.8% → 46.2% → 78.2%（Gemini 58.7%，脚本 23.5%）；4B collapse 修复到 90.7% vs healthy 91.3%。单行 EOS row 修复重复保留 96.6% 新增正确，而 LoRA/全量仅 40.1/39.7%。
- 能力扩展：决策 in-distribution 64.7%（GPT-6.3）超过 prompt 59.6%，接近 LoRA gold 64.1%，但 OOD 45.6% 低于 prompt 48.7%。稀疏 MoE 转换解决 218/250 GSM8K vs dense 231，A100 吞吐 1.17x。多模态 adapter CIDEr 0.556、WER 22.5。

一句话：直接无梯度编辑很少注入新推理能力，但行为控制、原地修复与架构调整能力随 editor 版本快速增强，成为数据与算法之外的第三条训练干预路径。

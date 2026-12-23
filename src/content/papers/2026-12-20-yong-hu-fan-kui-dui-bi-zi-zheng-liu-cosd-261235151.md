---
title: Contrastive Self-Distillation from User Feedback
title_zh: 用户反馈对比自蒸馏（CoSD）
authors:
- Changyue Wang
- Qingyao Ai
- Mo Yu
- Blaze Chen
- Weihang Su
- Min Zhang
- Yiqun Liu
affiliations:
- Department of Computer Science and Technology, Tsinghua University
- Tencent Hunyuan
arxiv_id: '2612.35151'
url: https://arxiv.org/abs/2612.35151
pdf_url: https://arxiv.org/pdf/2612.35151
published: '2026-12-20'
collected: '2026-12-23'
category: Training
direction: LLM 自蒸馏 · 用户反馈对齐
tags:
- Self-Distillation
- User Feedback
- Contrastive Learning
- LLM Alignment
- SDPO
one_liner: 提出 CoSD，用参考消息对比消除反馈自蒸馏中与消息无关的响应相关偏差，稳定从用户后续消息优化 LLM。
practical_value: '- 在利用隐式反馈（用户后续点击、修改 query、纠错、抱怨）做在线学习时，不要直接蒸馏“行为前后模型分数差”，因为其中混有与具体反馈无关、但依赖物品/回复的偏差（如空模板也会引起分数偏移）。可仿照
  CoSD，用随机参考负样本的分数作为对比基线，差值即可抵消该偏差，无需显式估计。

  - 对于对话式推荐/Agent，用户下一轮消息是廉价反馈信号，但直接用 SDPO 式的分数变化会导致模型在无关 token 上产生错误优势。换成“真实反馈分数
  − 多个随机参考消息平均分数”的 token 级优势，能更干净地提取反馈信息，且不增加生成成本。

  - 跨会话用户历史可以安全加入训练上下文，但必须保证所有分支（真实反馈分支、参考消息分支、更新分支）共享同一历史，使与反馈无关的用户先验影响在对比中抵消，只保留历史对当前消息解释的贡献。部署时无需该历史。

  - 参考消息采样建议做长度匹配并从同源语料随机抽取；k=3 是性价比高的选择，k 增大（1→7）指标单调提升但计算线性增加。该方法不依赖奖励模型、偏好标注或额外生成，可直接应用于生产日志。'
score: 8
source: huggingface-daily
depth: full_pdf
---

**动机**  
LLM 在真实部署中产生大量用户交互，用户很少给显式评分，但后续消息（纠错、澄清、不满）是廉价且丰富的反馈。SDPO 等自蒸馏方法把后续消息作为事后证据，读取后重评原回复，蒸馏 token 级分数变化。然而作者发现该分数变化包含系统性混杂：空模板或无关联消息也能产生与真实反馈相当规模的、随回复变化的分数偏移。直接蒸馏整个分数变化会把这一与当前反馈无关的成分写入更新。

**方法关键点**  
- 在用户话语模型下，SDPO 的优势可分解为 `r(o;c,y) - log Z(c,y) + κ(c,o)`，其中 `-log Z(c,y)` 只依赖回复 y、不依赖消息 o，是响应相关的混杂项。
- CoSD 将优势改为 `s_t(o+) - (1/k)∑_j s_t(o-_j)`，其中 `o-_j` 是从其他交互中按长度匹配采样的参考消息。由于参考分支和真实分支共享回复与模板，任何只依赖 (c,y) 的加性项精确抵消，无需估计。
- 允许跨会话用户历史 H 作为共享上下文放入所有分支，使 H 只影响对当前消息的解释，其引入的与消息无关的归一化影响在对比中取消。训练分支也条件于 H 以保证一致性；部署时 H 为空。

**关键实验**  
在 WildChat 和 WildFeedback 两个真实日志（各约 50k 交互）上训练 Qwen3-4B/8B、Olmo-3-7B-Instruct 三个 backbone。CoSD 在 AlpacaEval LC 和 Arena Creative 全部六个设置中超过 Base，Arena-Hard 五个设置中超过 Base。以 Qwen3-4B × WildChat 为例：CoSD LC 45.41 vs Base 32.75 vs SDPO 42.88；Arena Creative 15.76 vs 9.05 vs 11.63。SDPO 在部分设置中低于 Base，Gemma3-12B 上全面下降。模拟用户 on/off-policy 实验中，CoSD 在所有四个单元最终胜率高于 Base，SDPO 在三个单元低于 Base。随机消息控制中，CoSD 维持 Base（LC 32.54 vs 32.75），SDPO 崩溃到 23.87。k 从 1 增至 7，LC 单调升至 48.56，主实验取 k=3。

**最值得记住的一句话**  
用随机参考消息做对比基线，可以零成本消除自蒸馏中的响应相关混杂，让用户反馈信号更干净。

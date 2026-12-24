---
title: 'RevLLM: Training LLMs as Judges for Web-Scale Search Relevance'
title_zh: RevLLM：训练 LLM 作为网络级搜索相关性裁判
authors:
- Zhaoqiong Huang
- Shenyang Huang
- Xiaodi Sun
- Izzie Lau
- Arpita Das
- Thomas Reeves
- Michelle Chang
- Dongrong Xu
- Xiaolong Huang
- Siyue Huang
affiliations:
- Microsoft AI
arxiv_id: '2612.37843'
url: https://arxiv.org/abs/2612.37843
pdf_url: https://arxiv.org/pdf/2612.37843
published: '2026-12-22'
collected: '2026-12-24'
category: RecSys
direction: LLM 相关性裁判 · 课程学习
tags:
- LLM-as-judge
- Search Relevance
- Curriculum Learning
- Multi-Prompt Training
- Feature Masking
- CoT
one_liner: 提出两阶段课程学习与鲁棒性训练框架，使 LLM 在搜索相关性判断上超越编码器和前沿 API
practical_value: '- **两阶段课程学习可直接用于电商/广告相关性标注与裁判模型**：先用 LLM 生成大规模伪标签，结合 CTR、满意点击率等业务信号过滤出干净易样本，再对冲突样本做少量人工标注，能显著降低标注成本并提升训练数据质量，适合商品-query
  匹配、广告相关性质量分等场景。

  - **多提示训练（MPT）降低 prompt 敏感度**：reframing 策略（正向/负向视角）在实验中效果最好，可借鉴到 LLM 评分或抽取式任务中，通过让模型同时见过正向与负向提示，减少
  prompt 引入的偏差，提升生产环境 prompt 波动的鲁棒性。

  - **增量特征掩码（IFM）模拟工业特征缺失**：随机渐进式 mask 特征，能有效抵抗字段缺失（如商品标题/图片元数据缺失），比固定 dropout 更贴近真实业务；可以直接加入工业级
  LLM fine-tune，增强对脏数据和不稳定特征的容错。

  - **CoT 增强训练、单 token 推理的分离设计非常实用**：训练时引入思维链提升模型理解能力，推理时仍使用单 token 预测，兼顾准确率与吞吐，适合大规模离线评估或在线相关性打分的部署约束；同时实验表明该任务中
  SFT 优于 DPO/SimPO 等偏好对齐方法，避免不必要的复杂训练。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

## 动机
搜索相关性判断是搜索系统的基础，但工业级构建可靠 LLM 裁判面临噪声监督、内容异构、特征缺失、推理延迟高以及人工标注昂贵等挑战。现有 encoder 模型或 API 泛化不足，且 A/B 验证周期长，需要离线自动化高质量相关性标签与稳定监控指标。

## 方法关键点
- **两阶段课程学习**：第一阶段用 235K 大规模 LLM 生成标签，经语言检测、垃圾过滤、点击信号（QHCTR/QHSATCTR）筛选出干净易样本；第二阶段用 14.8K 高质量人工标注硬样本继续 fine-tune。
- **多提示训练（MPT）**：对同一 query-document 对使用 rephrasing、reframing（正/负视角）、scoring-flip（反转 0-5 标签）三类提示变体，降低 prompt 敏感度和过拟合。
- **增量特征掩码（IFM）**：训练中渐进式 mask 特征（如 0→0.2→0.5），模拟工业字段缺失，提升模型对稀疏特征的鲁棒性。
- **CoT 增强训练 + 单 token 推理**：训练时用 GPT-5 生成思维链 rationale，混合标准样本；推理时仅做单 token 预测，以保持高吞吐。
- **后处理粒度提升**：将离散标签 log-probabilities 通过概率加权映射为 [-25, 100] 连续分数，供下游排序监督使用。

## 关键实验与结果
在 10K 高一致人工标注集上评估，对比 encoder 基线（RoBERTa、DeBERTa-v3、ModernBERT）、前沿 API（GPT-5.4、DeepSeek-V3.2）及 decoder SFT 基线。RevLLM 在 Qwen3-30B-A3B 上取得 PointACC 57.23%、PairACC 71.99%、Spearman 0.72，显著优于 GPT-5.4 的 49.08% / 66.18% / 0.66，也全面超过 encoder 模型。消融显示 MPT、IFM、CoT 均带来增益；在 LLMJudge 公开基准上零样本性能与 GPT-5.4 持平，证明一定泛化能力。生产分析中 RevLLM 稳定性更高（MSE 0.0314 vs GPT-5.4 7.1102），判别力更强（平均排名退化得分差距 15.21 vs 11.75）。

## 最值得记住的一句话
CoT 只用于训练、推理仍单 token 输出的分离设计，在保持生产吞吐的同时获得思维链蒸馏的收益，是大规模 LLM 评估部署中的高可复用方案。

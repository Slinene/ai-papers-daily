---
title: 'RespExBench: From User Behavior to Response Experience Evaluation'
title_zh: RespExBench：从用户行为到响应体验评估
authors:
- Jingcheng Xie
- Xiaoyu Liu
- Hongzhan Chen
- Yaozong Shen
- Linjie Mu
- Haosheng Zou
- Yiqing Cai
- Xueyi Zhang
- Jeff Chen
affiliations:
- Tencent Yuanbao
- Tencent
arxiv_id: '2612.44511'
url: https://arxiv.org/abs/2612.44511
pdf_url: https://arxiv.org/pdf/2612.44511
published: '2026-12-28'
collected: '2026-12-29'
category: Eval
direction: 响应体验评估 · 奖励模型 · GRPO
tags:
- Response Experience
- Evaluation Benchmark
- Reward Model
- GRPO
- LLM-as-Judge
- User Behavior
one_liner: 以用户行为构建响应体验四维基准与 Style RM，GRPO 对齐提升 9.77 个百分点
practical_value: '- 对电商/Agent 的 LLM 回复体验评估：不要直接用 raw LLM judge，双向 order conflict 严重；用结构化
  Rubric（14 条分组、双向调用、合并）能显著提升 strict agreement，且可归因到具体维度。

  - 用户行为信号校准可复用：copy/screenshot 等不能直接当正反馈，要先与显式正负锚计算 lift，过滤未曝光和冲突样本；在线 SBS 对选择是低成本成对偏好确认，可用于验证场景级
  feature level。

  - RLHF/GRPO 奖励信号：用 generative pairwise RM（输入 context + response pair，只输出 A/B verdict
  token，双向平均）替代多个 judge calls，tie 率从 23.61% 降到 2.63%，吞吐高，适合在线 RL；训练数据用 human + SBS
  + targeted rewrite，不用 rubric pseudo-label。

  - 电商场景迁移：不同场景响应偏好不同（如商品对比要适度示例、upfront 结论、低冗余；法律政策要更多示例），可用 within-scenario positive-feedback
  rate + BH 检验从日志中挖取 scenario-specific 标准，再经 SBS 与专家修订，避免全局经验一刀切。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

## 动机

常规 LLM 评估主要看正确性和任务完成，但真实部署中响应体验直接影响阅读效率、用户信任与长期留存。回答可能正确却结构混乱、关键信息被埋没、多余追问或情绪回应不当。用户行为信号（点赞、复制、截图、重新生成、SBS 选择）噪声大且粒度粗，难以定位是布局、组织还是语气导致不满，因此需要一套场景自适应、可审计的响应体验评估框架。

## 方法关键点

- **行为校准与参考理想态**：在 200,023 个诊断会话、857,221 条响应上校准显式/隐式信号，用 anchor lift 识别复制/截图/书签等正向信号、重新生成等负向信号；经曝光时长和冲突过滤，得到 17,169 条无冲突样本，覆盖 23 个场景。
- **场景内关联挖掘**：按场景×特征 level 计算 positive-feedback rate，用卡方、BH 校正、Cramér's V 提取候选参考水平；再用 11,503 条在线 SBS 用户成对选择确认，经专家修订形成 14 条可执行 Rubric 标准，分属 presentation / content organization / interaction strategy / affective response。
- **基准构成**：476 题生成式评估集（固定 SFT 参考回复，双向 Rubric 评分）；两个 held-out 偏好集：3,075 对五专家 consensus、4,996 对四维 multi-source。
- **Style RM**：在 MoE-A3B backbone 上用约 5 万对偏好数据训练生成式 pairwise reward model，只输出 A/B verdict token，双向顺序平均得到连续偏好分，tie 率从 Rubric 的 23.61% 降至 2.63%。
- **GRPO 对齐**：HY3-295B-A30B 在 256 GPUs 上训练 6 天，任务奖励 + Style RM 体验奖励联合优化。

## 关键结果

- Rubric 在相同 backbone 上比 raw prompting 的 strict agreement 提升 13.1 个百分点：65.4% vs 52.3%；Style RM 达 70.9%。
- Style RM 在 4,996 对多源偏好集上 strict agreement 80.16%，远高于 off-the-shelf reward model（ArmoRM-8B 59.52%）和 prompted LLM judge（GPT-5.4 41.57%）。
- 模型四维诊断暴露单 scalar 掩盖的 trade-off：GPT-5.4 presentation 88.36% 但 interaction strategy 47.37%；Doubao Seed 2.1 Lite 则相反（94.43% vs 58.32%）。
- 加入 Style RM 的 GRPO 将 Rubric win rate 从 77.42% 提升到 87.18%（+9.77 pp），plain-text 长度无显著变化，基础任务质量均值 +0.09。

## 最值得记住的一句话

响应体验不能只看单一总分；四维与 criterion-level 诊断能暴露相反 trade-off，结构化 Rubric 负责可解释诊断，Style RM 负责高分辨率对齐信号。

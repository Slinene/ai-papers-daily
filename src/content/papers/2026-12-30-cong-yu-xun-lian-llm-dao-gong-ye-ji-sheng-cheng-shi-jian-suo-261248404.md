---
title: 'From Pretrained LLMs to Industrial Generative Retrieval: Adaptation, Personalization,
  and Efficiency'
title_zh: 从预训练 LLM 到工业级生成式检索：适配、个性化与效率
authors:
- Zida Liang
- Shuhang Chen
- Wencai Ye
- Chaoyi Wang
- Wenbin Luo
- Wenjin Wu
- Peng Jiang
affiliations:
- Kuaishou Technology
arxiv_id: '2612.48404'
url: https://arxiv.org/abs/2612.48404
pdf_url: https://arxiv.org/pdf/2612.48404
published: '2026-12-30'
collected: '2026-12-31'
category: GenRec
direction: 生成式推荐 · Semantic ID
tags:
- Generative Retrieval
- Semantic ID
- LLM
- WideTuning
- InterGate
- GRBeam
one_liner: KAD 用 WideTuning、InterGate、GRBeam 实现 LLM SID 生成式广告检索，线上电商广告收入 +2.23%
practical_value: '- 新 item/SID 目录适配：WideTuning 冻结原 FFN，只训练新增 64 个 FFN 中间通道和 SID embedding，参数量小（3.34M，比
  LoRA r=32 少 73.8%），grounding 后合并为单个 dense SwiGLU，无额外推理分支；电商新增货品/广告目录时可复用这种增量扩展，降低对通用能力的破坏。

  - 长用户画像压缩与动态融合：用离线 embedding + 4 个 soft token 表示长 profile，不拼进 prompt；InterGate 在每个位置用当前
  hidden state 对 soft token 做独立 sigmoid gate 并残差融合，让不同 SID 前缀按需取不同兴趣。适合电商/广告 side
  info 长文本，节省 400+ token，吞吐恢复且 hit 提升。

  - wide-beam SID 生成 inference：GRBeam 利用「长共享上下文 + 短 SID 后缀」的不对称性，从 prefill state 重放短后缀，不保存每
  beam 的 recurrent state；两级/三级 SID 在 256 beam 下比 OneLA 省 30-44% peak memory，吞吐损失≤1.2%。搭配
  prefix sharing、SID-only head、beam-axis query tiling，可支撑近线候选生成。

  - 训练 recipe：先 multi-task CPT（双向 SID↔text grounding、neighbor prediction、电商文本任务 +
  general rehearsal）再 retrieval SFT，full-SID Hit@128 从 direct SFT 0.110 提升到 0.304；这个方法可迁移到生成式召回、query
  推荐等需要 LLM 认 SID 的场景。'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
广告检索需要从海量广告库选候选；生成式检索让 LLM 直接生成 Semantic ID。但工业落地有三个问题：LLM 缺乏 SID 与内容/协同信号的关联，直接参数更新会破坏通用能力；长用户画像拼进 prompt 成本高，且不同 decode 步需要不同兴趣；wide beam 候选生成在 hybrid-attention LLM 上要保存每 beam 的 recurrent state，内存随 beam 宽线性增长。KAD 是为这三点做的统一框架。

**方法关键点**
- WideTuning：CPT 阶段冻结原参数，只在 SwiGLU FFN 中间层增加可训练通道（如 17 层每层 +64 通道，3.34M 参数），并训练新 SID embedding；新增分支等价合并成 dense FFN，训练后推理不增加结构。
- 多任务 CPT：双向 SID↔item text grounding、neighbor prediction、电商文本任务 + general rehearsal；再 retrieval SFT 预测用户下一个交互广告的 SID。
- InterGate：离线把长用户画像编码成 4 个 soft token；每个位置用当前 hidden state 与 soft token 投影交互，用 sigmoid gate 加权后残差融合，不占 prompt 长度。
- GRBeam：对 hybrid-attention LLM 的 wide-beam SID 生成，只保留 prefill state；decoding 时按共享 state 重放短 SID 后缀，不保存每 beam recurrent state；配合 prefix sharing、SID-only head、beam-axis query tiling。

**关键结果**
在 Kuaishou 电商广告线上 A/B（10% 流量，4000万+ 用户）总收入 +2.23%，订单支付率 +2.68%，低活用户收益更大；已全量服务 4 亿日活。离线：WideTuning 的 L1-2 Hit@128 为 .174，高于 full FT .117 / LoRA64 .101 / LoRA32 .075，且多数通用基准接近基座；CPT+SFT 的 full-SID Hit@128 .304，高于直接 SFT .110；InterGate 把全 profile 文本 409 token 压缩为 4 soft token 后 hit 从 .301 提升到 .335；GRBeam 两级 SID 比 OneLA 省 30-44% peak memory，吞吐损失不超过 1.2%。

---
title: VLM-Guided Cross-Encoders for Scalable Search Relevance
title_zh: VLM 引导的跨编码器实现可扩展搜索相关性
authors:
- Austin Jenkins
- Han Wang
- Sheng-Min Shih
- Mukuntha Narayanan Sundararaman
- Bonnie Liu
- Manas Pathak
- Pak-Ming Cheung
- Xi Chen
- Roberto Konow
affiliations:
- Pinterest, Inc.
arxiv_id: '2612.27420'
url: https://arxiv.org/abs/2612.27420
pdf_url: https://arxiv.org/pdf/2612.27420
published: '2026-12-16'
collected: '2026-12-18'
category: RecSys
direction: 搜索相关性 · VLM 蒸馏 Cross-Encoder
tags:
- VLM-as-a-Judge
- Cross-Encoder
- Knowledge Distillation
- Multimodal
- Search Relevance
- Serving Optimization
one_liner: 微调 VLM 做多模态相关性教师，蒸馏到带结构化特征的跨编码器学生，以在线优化落地 Pinterest 搜索
practical_value: '- 图文相关性评分场景可直接复用「VLM 离线教师 → 轻量学生」范式：教师直接吃图片像素而不是用 caption 代理，微调后用受限解码输出
  5 档概率分布，再蒸馏到线上模型；这比 text-only LLM 更能捕捉视觉属性，尤其适合商品搜索/广告相关性。

  - 在线 Cross-Encoder 部署的工程 trick 可搬：query 侧在线 tokenize 并缓存复用，商品/Pin 侧离线 tokenize 存
  KV，序列组装全部用 tensor ops 以兼容 CUDA graph；FP8 量化 transformer 可降低约 10% 整体延迟，6 层 50 token
  配置在保留大部分收益的同时控制延迟。

  - 学生模型采用「文本 cross-encoder + 结构化特征 DCNv2 + PinCLIP 视觉特征」混合架构，比纯文本 cross-encoder 更稳；蒸馏时保留教师软标签而不是硬标签，能保留等级间相似性和不确定性，对排序融合更友好。

  - 评估要单独划分 complex/multi-attribute query 集合，用 b5-sDCG 等针对最高相关档的指标观察收益；这类 query 是
  cross-encoder 和 VLM 监督收益最大的场景，也是说服业务方引入额外延迟和算力的关键证据。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
Pinterest 搜索排序依赖 semantic relevance 分数。旧方案用 text-only LLM 教师打分并蒸馏到 bi-encoder 学生，但教师缺乏直接图像理解，只能靠 caption 或元数据近似视觉；bi-encoder 独立编码 query 和 Pin，无法建模细粒度交互。在 query 变长、变对话化、多属性组合意图增多的趋势下，这种缺陷被放大。

**方法关键点**
- **VLM 教师**：微调 Qwen3-VL-4B，输入 query text + Pin 图片 + 文本元数据（title、description、board titles、engaged queries），输出 5 级相关性概率分布；用 LoRA 冻结视觉塔，vLLM 离线批推理，单 token 约束解码只取 1-5 标签 token，图像预取避免 GPU 等待 IO。训练数据约 0.8M 人工+GPT-5 标注对。
- **Cross-Encoder 学生**：用 multilingual MiniLM 对 query 和 Pin text 拼接做联合编码，Pin text 含 synthetic caption + 上述元数据；融合现有结构化特征栈（DCNv2 + MLP）及 PinCLIP 视觉特征，输出 5 级 logits；用教师软标签做蒸馏。
- **在线服务优化**：query 在线 tokenize 并缓存复用，Pin 离线 tokenize 存 KV；packed sequence 组装用纯 tensor ops 保证 CUDA graph 稳定；FP8 量化 transformer；联合选择 6 层、50 token 配置，牺牲部分精度换取吞吐。

**关键结果**
- 教师对比 text-only XLM-R baseline：Overall Acc +6.3%，RMSE -16.6%，QWK +5.6%；Complex query Acc +4.8%，RMSE -14.9%。
- 学生 50-token 6 层在 teacher-label 集上 Acc 0.793，RMSE 0.487，吞吐 182.1 batches/s；95.3% 预测与教师相差 ≤1 档。
- Online A/B：full framework 在 US General sDCG +0.61%、b5-sDCG +3.08%；US Complex sDCG +0.86%、b5-sDCG +6.43%。50-token 被选为生产配置，因其吞吐比 100-token 提高一倍以上。
- 长期两个月 A/B（每臂约 12.5M 用户）：Impressions +2.3%，Repins +5.4%，Product repins +5.7%。

**最值得记住的一句话**
视觉 grounding + cross-encoder 交互建模对复杂多属性查询的增益最大，离线 VLM 教师蒸馏与 50-token 6 层 cross-encoder + 工程优化可以在生产延迟约束下实现显著线上收益。

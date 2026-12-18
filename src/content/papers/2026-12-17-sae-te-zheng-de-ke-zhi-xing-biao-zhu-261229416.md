---
title: Executable annotations of SAE features
title_zh: SAE 特征的可执行标注
authors:
- Aditya N. Singh
affiliations:
- University of Chicago
- Chicago Center for Theoretical Chemistry
arxiv_id: '2612.29416'
url: https://arxiv.org/abs/2612.29416
pdf_url: https://arxiv.org/pdf/2612.29416
published: '2026-12-17'
collected: '2026-12-18'
category: Other
direction: SAE 特征可解释性 · 自动标注
tags:
- SAE
- interpretability
- feature annotation
- LLM
- linear threshold function
one_liner: 用单调线性阈值函数学习 token 上下文布尔函数，替代 LLM 描述进行特征标注，自然流行度下性能大幅提升
practical_value: '- 替代 LLM 文本描述，直接用可执行检测器（LTF over token/offset）做在线概念触发判断，可在 query/商品描述流中实时过滤或打标，避免
  LLM 推理延迟和成本。

  - 借鉴自然流行度评估思路：业务中构建概念标签或评测集时，应使用真实分布而非平衡采样，否则会严重高估罕见概念的检测效果。

  - 纯 token 级线性阈值函数可解释性好、训练快（147k 特征 7 小时），适合大规模特征字典的自动审计与归因，可用于推荐模型 embedding 的特征解释和
  bad case 分析。

  - 方法对多语言概念、模板和叠加结构有直接暴露能力，可迁移到跨语言 query 理解或模板化内容的识别。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：SAE 特征在实际中依赖文本描述进行解释，但现有评估使用平衡准确率，与特征自然出现率（10^-4）严重脱节；重新按自然流行度评估后，LLM 描述的 F1 降至 0.01–0.05，且描述概念比特征本身普遍 40–200 倍，说明文本描述不可靠。

**方法关键点**：将特征标注等价于学习 token 及其上下文 one-hot 编码上的布尔函数；采用单调线性阈值函数（LTF）在 (offset, token) 字面上进行学习，得到可直接逐 token 检测的可执行标注。该方法无需 LLM，纯 token 级线性模型，训练高效。

**关键结果**：在三个 GemmaScope 字典的 147k 特征上，新标注在该领域基准上优于 LLM 描述，自然流行度下 F1 高约 5–24 倍；能区分平衡评估无法分辨的特征层级，权重直接暴露多语言概念、模板和叠加；同样方法在蛋白语言模型上恢复锌指间距、Kelch 重复、P-loop 等结构基序；单四-GH200 节点 7 小时完成全部标注与评估。

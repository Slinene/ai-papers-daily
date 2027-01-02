---
title: 'Remembering Can Cause Forgetting, and Should: Retrieval-Induced Inhibition
  Against Proactive Interference in LLMs'
title_zh: 检索诱导抑制：无需训练消除 LLM 前摄干扰
authors:
- Arya Fayyazi
- Saeid Shokoufa
- Seyedarmin Azizi
- Erfan Baghaei Portaghloo
- Mehdi Kamal
- Massoud Pedram
arxiv_id: '2612.48018'
url: https://arxiv.org/abs/2612.48018
pdf_url: https://arxiv.org/pdf/2612.48018
published: '2026-12-29'
collected: '2027-01-02'
category: LLM
direction: LLM 动态知识更新与记忆抑制
tags:
- retrieval-induced inhibition
- proactive interference
- attention modification
- knowledge update
- training-free
- LLM memory
one_liner: 提出训练无关的注意力修改方法 RII，抑制旧事实检索，大幅提升频繁更新事实上的准确率
practical_value: '- 在商品价格、库存、活动规则等高频更新的 LLM 应用（如商品问答、导购 Agent）中，RII 可作为推理时即插即用的注意力抑制
  trick：记录检索头对旧 token 的关注，并按比例降低后续注意力，无需微调或标签，适合快速上线。

  - RAG/知识库频繁修订场景中，可将 RII 用于抑制旧文档片段被再次检索或聚焦，缓解新旧事实混淆；对广告创意版本迭代、推送文案中的时效性信息尤其有用。

  - 部署前使用论文提到的无标签检查，评估模型是否对当前有效事实也产生抑制，避免相似事实被误伤；对敏感业务可先做小样本 A/B。

  - 注意代价：RII 会牺牲部分与旧事实相似的有效事实检索，对于强依赖精确属性（如价格、库存）的场景需权衡收益与误抑制风险。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：LLM 在阅读文本后遇到事实更新时，常输出旧值；更新越频繁，前摄干扰越严重，且提示词难以解决。人类记忆通过检索一个记忆来抑制竞争记忆，这为 LLM 提供了可迁移机制。

**方法关键点**：提出 retrieval-induced inhibition (RII)，一种训练无关、无需标签的注意力修改方法。先识别某些 attention heads 在遇到当前词时会回看该词此前出现位置之后的上下文；推理时记录这些 heads 的关注位置及其强度，构成“trace”；后续按 trace 比例降低对这些位置的注意力，从而抑制被检索到的旧值。只需一个强度参数，无需位置标注。

**关键结果**：在 PI-LLM 测试中，每个 key 更新 24 次时，Qwen2.5-7B 准确率从 0.017 提升到 0.733，Qwen2.5-72B 从 0.457 提升到 0.664。在修订事实问题上，14 个模型中有 10 个获得改进，最高提升 0.48。方法对改写更新和第三方基准同样有效，且优于已发表的 training-free 方法。代价是与被更改事实相似的有效事实会受到一定抑制；无标签检查可预警模型是否也会抑制当前值。

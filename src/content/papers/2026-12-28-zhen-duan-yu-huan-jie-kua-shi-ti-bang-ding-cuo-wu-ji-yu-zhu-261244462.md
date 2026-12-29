---
title: Diagnosing and Mitigating Cross-Entity Binding Errors through Attention Head
  Interventions
title_zh: 诊断与缓解跨实体绑定错误：基于注意力头干预
authors:
- Yibo Liu
- Guolong Zheng
- Huizhen Huang
- Xu Yang
- Chen Hou
- Tao Huang
affiliations:
- School of Computer and Big Data, Minjiang University
- School of Computer and Security Engineering, Minjiang University
arxiv_id: '2612.44462'
url: https://arxiv.org/abs/2612.44462
pdf_url: https://arxiv.org/pdf/2612.44462
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: LLM 注意力机制诊断与推理干预
tags:
- attention heads
- entity binding
- RAG
- inference-time intervention
- mechanistic interpretability
- long context
one_liner: 识别可预测跨实体归因错误的绑定注意力头，提出BCAS推理时干预将实体交换率从15.0%降至0.9%
practical_value: '- 在RAG、多实体商品参数对比或客服Agent场景中，可用少量业务语料（如30篇短文）识别“绑定头”，通过推理时重定向注意力减少信息张冠李戴，避免商品属性串味。

  - BCAS属于无训练干预，只修改top heads的注意力，线上部署成本低；对长上下文（32K tokens）、跨格式、跨语言可迁移，适合搜索推荐系统中的长文档抽取与解释生成。

  - 绑定头与检索头只有部分重叠，说明实体属性对齐不能只靠优化检索或上下文召回，可单独监控注意力竞争作为在线诊断指标，针对绑定头做定向干预。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：LLM在RAG或多实体上下文中常把检索到的信息归到错误实体上，例如问Helios Grid却返回Vanguard Cloud的吞吐，值存在于上下文但实体关联错误。方法：通过测量查询实体与其他实体间的注意力竞争，识别一组稀疏注意力头“Binding Heads”，其注意力模式可靠预测跨实体归因错误。这些头与检索头部分重叠，但在层深度和功能行为上存在系统差异。在5个模型上，对top 15%头做反事实激活补丁，可将64.7%的初始正确答案翻转为精确反事实答案，而层匹配随机头仅17.1%。基于此提出Binding Conflict-Aware Steering (BCAS)，一种推理时干预方法，选择性将注意力重定向到查询实体。关键结果：13个模型上平均实体交换率从15.0%降至0.9%；仅用30篇英文短文识别的头可跨上下文长度、输入格式和语言迁移；在32K tokens下，6个模型平均抽取准确率从74.4%提升至97.6%。

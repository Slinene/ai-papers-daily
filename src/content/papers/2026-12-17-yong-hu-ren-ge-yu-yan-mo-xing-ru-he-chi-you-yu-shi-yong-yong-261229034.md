---
title: 'Usersonas: How Language Models Hold and Use Information About the User'
title_zh: 用户人格：语言模型如何持有与使用用户信息
authors:
- Anna B. Stephenson
- Ondřej Havlíček
- Ivar Frisch
- Raymond Douglas
- Jan Kulveit
affiliations:
- ACS Research
- Center for Theoretical Study, Charles University
arxiv_id: '2612.29034'
url: https://arxiv.org/abs/2612.29034
pdf_url: https://arxiv.org/pdf/2612.29034
published: '2026-12-17'
collected: '2026-12-18'
category: LLM
direction: LLM 用户建模与个性化行为分析
tags:
- usersona
- LLM
- interpretability
- user modeling
- activation steering
- personalization
one_liner: 揭示后训练语言模型会推断“用户人格”并影响生成，但自我报告与实际回复可能冲突，用户词和模板 token 是主要信息源
practical_value: '- 构建基于 LLM 的个性化推荐或客服 Agent 时，不要仅依赖询问模型“用户画像”来评估其个性化行为，需直接在目标行为（推荐、回复风格）上做评测，因为模型的陈述与实际处理可能脱节。

  - 用户信息读取主要来自用户输入词和对话模板 token，而非助手历史回复；在做 activation steering 或缓存时，可针对用户轮和模板 token
  进行提取/干预，以更高效地控制用户敏感性。

  - 模型可同时编码“被告诉的用户属性”和“从文本推断的用户属性”，冲突时行为更偏向推断而非指令；系统提示中直接设定用户角色（如“用户是儿童”）可能不足以覆盖从交互中自动推断出的特征，需要额外约束或针对特定行为做校准。

  - 情感方向在用户和助手角色间有共享结构，可复用：对用户情感维度的激活进行读取或 steering 可迁移到助手角色，用于情感一致性或风格控制。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**
后训练语言模型被设计成助手，但预训练模型可以同时扮演助手和用户。后训练后，助手仍会推断“用户是谁”，这种推断被称为 usersona，并据此塑造回复。理解模型如何获取和使用用户信息，决定了用户被如何对待。

**方法关键点**
在开放权重模型中追踪信息从用户话语和系统提示进入助手回复的路径。对比模型被直接告知的用户属性与从用户写作中推断的属性；通过替换不同位置（用户词、模板 token、脚本化助手回复）的激活来量化各来源的贡献；分析用户与助手两个角色的情感方向空间及重叠。

**关键结果数字**
- 模型对用户的描述与实际处理可能不一致：被告知用户是儿童而用户写作像成人时，直接询问回答“用户是成人”，但回复却常像对孩子。
- 替换用户词位置的激活可去除 45%–73% 的 warmth 读取，替换模板 token 去除 27%–46%，替换脚本化助手回复最多去除 14%。
- 16 种情感在用户和助手角色的方向部分分离，但在同一 token 读取时重叠（平均 cosine 0.18–0.38），情感排列在两种角色间高度相关（r = 0.59–0.89）。
- 读取或 steering 一个角色的情感会连带影响另一个角色。

结论：仅询问模型关于其用户的信息并不可靠，任何对模型适应性的改动都必须在目标行为上进行验证。

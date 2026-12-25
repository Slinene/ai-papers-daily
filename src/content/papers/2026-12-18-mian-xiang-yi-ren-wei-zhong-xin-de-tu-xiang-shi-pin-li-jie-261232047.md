---
title: 'Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding'
title_zh: 面向以人为中心的图像视频理解的视觉语言模型 Human-Venus
authors:
- Xiaoyang Yi
- Wei Zhang
- Qi Guo
- Xiang Zeng
- Tong Niu
- Yuge Huang
- Jian Liu
- Weiqiang Wang
affiliations:
- Ant Group
arxiv_id: '2612.32047'
url: https://arxiv.org/abs/2612.32047
pdf_url: https://arxiv.org/pdf/2612.32047
published: '2026-12-18'
collected: '2026-12-25'
category: Multimodal
direction: 多模态大模型 · 身份感知人类理解
tags:
- Vision-Language Model
- Human-Centric Understanding
- Identity-Aware
- LoRA
- MoE
- Multimodal
one_liner: 提出身份感知人类理解框架，构建细粒度个体理解的 VLM，并在多个基准上领先
practical_value: '- **身份感知的用户理解**：借鉴其“身份-外观状态-行为轨迹-交互-意图”五维框架，在推荐系统中构建用户细粒度画像，将长期身份与短期行为结合，提升个性化推荐。

  - **多任务训练策略**：采用共享 LoRA + 多模态条件稀疏专家路由（MoE）联合学习多个相关任务，可应用于多目标推荐（点击率、转化率、停留时长）或多模态商品理解，提高参数效率和任务间迁移。

  - **多粒度证据链数据构建**：将不同来源标注链接成 person-specific evidence chains，可迁移到电商用户行为链或商品知识图谱构建，生成高质量训练数据。

  - **评估指标设计**：Individua 强调行为与意图、情境的关联，可借鉴构建“用户意图理解”评测集，衡量推荐系统是否真正理解用户需求而非仅做协同过滤。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：现有多模态大模型虽能描述事件，但难以对每个参与者的行为给出连贯解释。该工作提出身份感知人类理解框架，以个体为分析单元，关联其持久身份与变化的外观行为，覆盖五维：外观状态、行为轨迹、人际交互、环境交互、意图解释。

**方法**：基于该框架开发 Human-Venus，一个人本中心的多模态大模型。通过链接多源标注构建个体特异性证据链，形成超过 620,000 条多粒度训练样本。在多任务监督微调中，采用共享低秩适应（LoRA）和受多模态条件控制的稀疏专家路由（MoE）进行五维联合学习。同时提出 Individua 基准，包含 5,000 个问题、18 个子任务，问题与参考答案关联个体行为、角色与意图情境。

**结果**：与 14 个开源模型及 GPT-5.6-Sol、Gemini-3.7-Flash、Qwen3.8-Max 三个闭源模型对比，Human-Venus 在 Individua 及 8 个公开人类中心基准中的 7 个上排名第一，并在 3 个通用视频基准上超过基础模型，展现强跨任务泛化。

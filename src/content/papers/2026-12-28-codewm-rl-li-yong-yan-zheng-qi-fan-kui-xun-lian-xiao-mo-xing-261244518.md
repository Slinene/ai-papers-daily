---
title: 'CodeWM-RL: Training a Small Language Model to Write Executable World Models
  from Verifier Feedback'
title_zh: CodeWM-RL：利用验证器反馈训练小模型编写可执行世界模型
authors:
- Jiaxin Bai
- Jiaxuan Xiong
- Weizhi Fei
- Hao Shi
- Hongjun Xu
- Yufei Li
- Yisen Gao
- Haoyu Huang
- Zhongwei Xie
- Hong Ting Tsang
affiliations:
- Hong Kong Baptist University
- Tsinghua University
- The Hong Kong University of Science and Technology
- The Hong Kong University of Science and Technology (Guangzhou)
arxiv_id: '2612.44518'
url: https://arxiv.org/abs/2612.44518
pdf_url: https://arxiv.org/pdf/2612.44518
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM 程序合成 · 世界模型
tags:
- World Model
- RL
- Code Generation
- Planning
- Verifier Feedback
one_liner: 针对世界模型程序合成，按模块使用不同训练信号：稀有交互等权 replay、奖励预测不用 RL、按规划有用性选择，小模型超越大模型
practical_value: '- 在构建用户模拟器或环境模型时，借鉴其“稀有交互等权 replay reward”：对长尾行为（如购买、收藏、加购）做采样加权，避免模型只学高频浏览而忽略关键转化信号。

  - 不同预测目标解耦训练：奖励/转化等稀疏信号用 SFT 而非 RL，状态转移等稠密信号用 RL 提升；这可以迁移到多任务生成式推荐，避免 RL 破坏稀疏的 reward
  预测。

  - 模型选择不应只看离线预测准确率，而要用下游 planner/策略的有用性筛选；对应推荐中离线 AUC 高不等同线上收益，可以在模型评估中加入下游决策仿真。

  - 小模型可通过结构化 verifier feedback 配合 test-time search 大幅提升，降低对 671B 级大模型的依赖，适合线上成本敏感的推荐/Agent
  场景。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**：可执行世界模型以程序形式模拟环境状态转移和奖励，支持规划 Agent 使用。从随机探索日志训练小模型编写此类程序时，标准 SFT 和 RL 均存在缺陷：日志精确重放导致模型走捷径、忽略稀有交互（如拾取钥匙）；RL 虽改善状态预测但破坏奖励预测，因为随机探索很少暴露奖励；且转移预测更准并不等于规划更好。

**方法关键点**：提出 CodeWM-RL，对程序各部分使用最能教会它的信号：① 设计 replay reward，对稀有交互与频繁交互等权，避免捷径；② 奖励预测使用不带 RL 的 SFT 模型，防止 RL 破坏稀疏奖励信号；③ 程序选择依据对 planner 的有用性而非单纯的转移准确率。

**关键结果**：在 Qwen3.5-4B 上，测试集成功率从 SFT 的 36.3% 提升到 44.2%；全部 33 个环境成功率从 31.8% 提升到 47.7%；同等预算下 test-time search 效果翻倍以上。方法迁移到 Llama-3.1-8B 同样有效；结合 reasoning 的 Qwen3.5-9B 测试集达 64.0%，匹配或超过 zero-shot DeepSeek-V3 671B，并在 9 个未见任务上达 88.5%。

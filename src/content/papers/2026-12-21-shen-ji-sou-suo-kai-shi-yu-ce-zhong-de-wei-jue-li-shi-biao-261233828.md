---
title: 'When Historical Labels Are Still Pending: Auditing Search-Onset Prediction
  at Feed Impressions'
title_zh: 审计搜索开始预测中的未决历史标签问题
authors:
- Jiandong Ding
affiliations:
- Fudan University
arxiv_id: '2612.33828'
url: https://arxiv.org/abs/2612.33828
pdf_url: https://arxiv.org/pdf/2612.33828
published: '2026-12-21'
collected: '2026-12-22'
category: Eval
direction: 搜索行为预测 · 时间泄漏审计
tags:
- temporal leakage
- label availability
- search onset prediction
- offline evaluation
- recommender systems
one_liner: 揭示搜索开始预测中历史标签未决导致的时间泄漏，提出 resolution-gated 评估并量化其影响
practical_value: '- 在电商/广告的延迟转化场景（如点击后 7 天购买）中，训练或评估时序模型时，务必保证历史特征中不包含样本“将来”才确定的标签。可借鉴
  resolution-gated 规则：只有当结果事件已发生，才允许该样本的标签进入特征或标签集。

  - 离线评估除了全局时间切分，还需逐预测点检查标签可用性，否则会因数据泄漏虚高指标（论文中 AP 从 0.571 降至 0.252，且模型排名反转）。实现时可在特征管道中回放事件历史，模拟真实线上可观测状态。

  - 会话起始（session start）时刻所有已保留标签均已决，此时泄漏消失；但密集交互流（如 feed 流相邻请求）存在大量 pending 标签，需重点审计。可以在会话边界重置特征状态，或对相邻请求的依赖进行显式
  lag 处理。

  - 若使用神经点过程等时序模型预测用户未来行为（搜索、购买），要避免 event-time access 造成的虚假提升，应以 resolution-gated
  结果作为最终性能报告。'
score: 7
source: arxiv-cs.IR
depth: abstract
---

**动机**：搜索开始预测常从 app 启动迁移到 feed 流场景，但 feed 流中多个 impression 可能发生在同一次搜索之前，导致历史标签在预测时尚未确定。过早使用 pending 标签会泄漏目标信息，使离线评估失真。

**方法关键点**：作者固定观测事件序列，比较两种标签访问规则：event-time access（立即提供历史标签）和 resolution-gated access（等待结果确定后才提供）。在 Qilin 数据集上，使用神经点过程 NHP-OAM 和 HGBDT 模型，在不同历史窗口（六小时、30 分钟）和会话起点进行评估。

**关键结果**：在密集 Qilin impressions 上，resolution-gated 使 NHP-OAM 平均 AP 从 0.571 降至 0.252，排名逆转（低于 timing baseline 0.302 AP）。所有 8,522 个 pending 正例历史槽都指向确定当前目标的搜索，覆盖 1,710 个正预测和 430 个不同搜索。在会话起点，所有标签已决，两种规则下 HGBDT 均得 0.153 AP。早期访问在六小时历史和固定 30 分钟窗口下仍带来虚假提升（+0.334 和 +0.714）。结论：基准测试应检查训练目标在切分点前已解决，及历史标签在预测时可用。

---
title: 'WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?'
title_zh: WebsiteBench：AI代理能否通过浏览器探索重建网站？
authors:
- Yuxuan Zhang
- Yiwen Xie
- Haoxiang Cao
- Shaoyong Li
- Hao Zhang
- Dingjie Song
- Junwen Miao
- Tianlin Qu
- Xinyang Bai
- Yuxuan Wu
affiliations:
- University of British Columbia
- Vector Institute
- Carnegie Mellon University
- University of Waterloo
- Google
arxiv_id: '2612.39766'
url: https://arxiv.org/abs/2612.39766
pdf_url: https://arxiv.org/pdf/2612.39766
published: '2026-12-23'
collected: '2026-12-24'
category: Eval
direction: AI Agent 网页交互与代码生成评估
tags:
- Agent
- Benchmark
- Web Exploration
- Code Generation
- Evaluation
one_liner: 构建70个全栈网站重建基准，揭示当前Agent在网页交互与状态复现上的显著不足
practical_value: '- 在电商竞品分析或自动化建站场景中，若用Agent模仿参考网站，应重点评估购物车、登录态等有状态流程，因为当前模型交互工作流通过率仅21.8%，远低于静态页面响应的71.2%；工程上需加入状态持久化测试用例。

  - 人类探索轨迹能显著提升Agent表现（平均每站分数从2.8%到9.8%），可借鉴为：在业务中采集专家用户操作日志或点击流作为few-shot示范，辅助Agent理解任务流程。

  - 三种典型失败模式（探索不足、未实现观察到的行为、提前停止）提示：设计Agent工作流时应增加强制探索步数、对已观察行为进行回归验证、设置基于测试覆盖率的停止条件，避免模型过早收敛。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

**动机**：评估AI代理能否仅通过浏览器交互理解并重建一个全栈网站，以衡量其在复杂环境下的探索、理解与代码生成能力。

**方法关键点**：构建WebsiteBench，包含70个专家构建的全栈网站；每个任务中，代理有16小时通过浏览器探索参考网站，并构建离线副本，无源码访问。评估使用46916个隐藏测试，覆盖页面响应、视觉保真、多步交互和重启后的状态持久性。同时分析轨迹，识别失败模式，并实验提供人类探索轨迹的影响。

**关键结果**：八个前沿模型总体测试通过率7.3%-26.1%。最佳模型Claude Opus 5.5页面响应通过率71.2%，但交互工作流仅21.8%。代理未能复现其探索过的有状态工作流的89.7%。提供人类探索轨迹给Grok 4.6后，平均每站分数从2.8%提升至9.8%。失败模式包括探索不足、未实现观察行为、提前停止。

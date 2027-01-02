---
title: 'Where Semantic Cache Verifiers Break: Minimal Pairs, Uncertainty, and Calibration
  Drift'
title_zh: 语义缓存验证器失效点：最小对、不确定性与校准漂移
authors:
- Chengyou Xin
- Maryam Aly Mohamed Aly Abouelseoud
affiliations:
- LoopDot AI Research
- Alexandria University
arxiv_id: '2612.49380'
url: https://arxiv.org/abs/2612.49380
pdf_url: https://arxiv.org/pdf/2612.49380
published: '2026-12-30'
collected: '2027-01-02'
category: Eval
direction: LLM 语义缓存验证与在线校准评估
tags:
- semantic cache
- cross-encoder
- calibration
- minimal pairs
- uncertainty
- conformal prediction
one_liner: 对语义缓存验证器做压力测试，发现最小对、不确定性门控和校准漂移均导致现有方案失效
practical_value: '- 验证语义缓存不要只盯自然流量或误接受率：构造最小对抗对和同尺寸正确改写，分开报误接受与误拒；词面 diff 特征会误杀同义改写，不建议作为主判据。

  - 选型优先 NLI 预训练 cross-encoder，并用业务 hard negatives 做 targeted fine-tune；若只有弱验证器，保留
  embedding 检索相似度作为辅助特征。

  - 线上阈值策略：成本调优阈值 + 周期性重标定即可，margin deferral / per-request conformal 在实验中没有带来增益；缓存持续填充时一定要在线更新阈值，不能
  fit-then-freeze。

  - 高风险业务字段（价格、库存、优惠、推荐理由）不要只依赖单个验证器；可加规则/结构化校验，并监控 accepted hits 错误率而非仅请求级目标。'
score: 6
source: arxiv-cs.IR
depth: abstract
---

动机：语义缓存常用小型 cross-encoder + 标定阈值判定模糊命中，但自然流量下难以暴露风险。方法：在三个基准流和一个真实客服流上做压力测试，覆盖最小对抗对、正确改写、margin deferral、conformal gate、在线/冻结阈值。结果：306 个 LLM 生成最小对中，现成验证器在强制验证下接受 84.0%，域内微调无效；词级 diff 把误接受降到 12.4% 但主要靠拒绝正确改写。大小匹配的正确改写上 diff 全面变差，仅 NLI 预训练 cross-encoder + 目标数据明显优于相似度（AUC 0.82–0.86 vs 0.68），但在 10% 误拒下仍接受 41–51% 对抗对。Margin deferral 与逐请求 conformal gate 不优于带周期性重标定的成本阈值。检索相似度只对弱验证器有帮助；两候选级联中第二候选正确率随缓存填充从 0% 升至 83%，使 fit-then-freeze 失效；全反馈在线阈值可维持 5% 目标（实测 4.8–6.4%），但无前瞻保证，冻结阈值对已接受命中错误率偏离目标。

---
title: Experience-Guided Behavior Adaptation for Large Language Models
title_zh: 经验引导的大语言模型行为适应
authors:
- Iknoor Singh
- Harjot Singh
- Abhishek Tripathi
- Niresh Agarwal
- Murat Sensoy
affiliations:
- Amazon
arxiv_id: '2612.37377'
url: https://arxiv.org/abs/2612.37377
pdf_url: https://arxiv.org/pdf/2612.37377
published: '2026-12-22'
collected: '2026-12-23'
category: LLM
direction: LLM 经验引导 · 上下文 bandit
tags:
- Thompson Sampling
- Contextual Bandit
- LLM Memory
- Test-time Adaptation
- Cross-model Transfer
one_liner: 冻结LLM从过去失败提炼可复用指导，用Beta后验与Thompson采样选择有效上下文增广，跨模型迁移
practical_value: '- 借鉴「经验库 + 后验有效性估计」：在 Agent 的 prompt 管理、RAG 检索重排或推荐系统知识库中，不要只看语义相似度，为每条知识/提示维护统计有效性（如点击、转化、任务成功率），用
  Beta 后验或类似 bandit 方法做探索-利用平衡，自动淘汰无效内容，减少上下文噪声。

  - 离线构建、在线检索分离：将「失败案例 → 可复用指导」的归纳放在离线由 supervisor LLM 完成，在线只做向量召回 + 后验重排，降低延迟和成本，适合电商/搜索实时场景。

  - 跨模型/跨场景迁移：从弱模型或窄域挖掘的指导规则可以迁移到强模型或主推荐链路，构建共享经验仓库，但要先验证指导的普适性。

  - 具体 trick：使用 Beta(1,1) 先验做 Thompson 采样，与余弦相似度相乘打分，可以用于推荐中的冷启动或长尾物品曝光，维护每个臂的后验收敛，避免过早淘汰。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

## 动机
LLM 在推理任务中反复犯相同错误，参数冻结使其无法跨会话积累经验。RAG 依赖语义相似度检索，忽略经验是否真正有效；记忆库假设有界且可直接注入，无法随经验累积动态筛选。需要一个能验证、筛选并复用失败经验的方法。

## 方法关键点
- 将每个可复用指导 `guidance = (guidance, minimal example)` 视为一个 contextual bandit 的臂，从失败交互中由 supervisor LLM 提炼候选，验证有效后入库。
- 每个指导维护 Beta 后验：先验 Beta(1,1)，成功则 α+1，失败则 β+1，后验均值表示有效性。
- 检索分两阶段：先向量余弦相似度召回 top-K 候选，再利用 Thompson 采样重排序，`score = cosine(eq, eg) × ~p_g`，其中 `~p_g ~ Beta(α, β)`。语义相关性和后验可靠性联合打分，无效指导被自然降权，无需显式剪枝。
- 支持冻结库部署：离线构建指导库，在线只做检索和推理，与 guidance 生成完全解耦，降低推理开销。
- 跨模型迁移：从弱模型 Qwen3 4B 生成的指导可用于强模型 Haiku 4.5，说明指导捕获了任务级可迁移推理模式。

## 关键实验
在 MMLU-Pro 六个域、GPQA Main/Diamond、AIME 2020-2024、MBPP 上评估。对比直接生成和 5-shot RAG。两种模式：渐进生成（从过去失败构建库，纠正未来错误）与冻结库（部署）。

核心数字：
- Haiku 4.5 在 MMLU-Pro Physics 上恢复率 69.5%，Chemistry 提升 +26.1%，GPQA Diamond 提升 +16.6%。
- Qwen3 4B 提升较小（MBPP +6.7%），说明小模型利用指导能力有限。
- 跨模型迁移：Haiku 4.5 使用 Qwen3 4B 生成的指导，Physics +23.2%，Chemistry +25.1%，GPQA Diamond +15.9%。
- 对比 Dynamic Cheatsheet：本方法在 MMLU-Pro Physics & Engineering 上 89.2% 和 78.0%，DC 为 83.8% 和 60.0%。
- Thompson 采样在指导获得足够评估（TS10，每个指导 10 次评估）后效果最佳。

## 最值得记住的一句话
把从错误中提炼的可复用指导当作 bandit 的臂，用 Beta 后验和 Thompson 采样动态选择上下文增广，冻结 LLM 也能跨会话稳定改进，甚至跨模型迁移。

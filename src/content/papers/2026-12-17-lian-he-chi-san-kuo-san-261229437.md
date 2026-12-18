---
title: Joint Discrete Diffusion
title_zh: 联合离散扩散
authors:
- Andreas Bjerregaard
- Ole Winther
affiliations:
- University of Copenhagen
- Technical University of Denmark
arxiv_id: '2612.29437'
url: https://arxiv.org/abs/2612.29437
pdf_url: https://arxiv.org/pdf/2612.29437
published: '2026-12-17'
collected: '2026-12-18'
category: LLM
direction: 离散扩散 · 联合解码加速
tags:
- Discrete Diffusion
- CRF
- Language Model
- Decoding Acceleration
- Low-rank
- Reveal-all
one_liner: 冻结扩散骨干上加小型CRF头和reveal-all目标，实现少步数高质量并行解码
practical_value: '- 在需要低延迟文本生成的场景（如广告文案、搜索 query 生成、push 文案），可以在冻结 LLM/diffusion 骨干上加一个约
  100k 参数的 CRF head，不微调大模型即可将采样步数减半，获得约 1.9× 吞吐提升。

  - `reveal-all` 训练目标值得借鉴：对于少步数解码或小样本任务，一次性揭示所有缺失 token 比局部小 mask 能更好地监督 token 间依赖，适合需要联合生成多个词的任务，如
  query 扩展、话题推荐。

  - 低秩上下文参数化 pairwise transitions 以极小参数开销建模联合分布，可尝试用于在线推理中的轻量级依赖增强，避免全量微调的高成本。

  - 跨领域共享 head 的有效性表明，局部 token 依赖模式具有通用性，可尝试在电商不同业务域之间共享轻量模块，降低维护成本。'
score: 7
source: arxiv-cs.LG
depth: abstract
---

**动机**  
离散扩散语言模型支持并行生成多个 token，但通常每步内独立采样，步数低时质量下降严重，需要可处理的联合 token 分布模型。  

**方法关键点**  
JoDD 在冻结的扩散 backbone 上添加一个小型线性链条件随机场（CRF）头，对所有缺失 token 的联合分布建模，具备精确的全词表归一化、边缘化和采样。两个关键设计：1）低秩上下文参数化的 pairwise transitions，只增加约 100k 参数，开销极小；2）reveal-all 训练目标，一次性为所有缺失 token 打分，替代标准 small-reveal ELBO，从而更充分地监督 token 间依赖，且让单一 head 适配任意去噪步数。  

**关键结果**  
在 iLLaDA、Dream、MDLM、Duo 四个冻结 backbone 上，JoDD 以一半步数超过原生解码，吞吐提升约 1.9×，并保持 token 熵。人工 text-arena 评估中，评审员强烈偏好 JoDD，优于 1.7× 更慢的微调模型和其他联合方法。跨领域共享 head 扩展到数学和代码任务，匹配微调精度且速度约 1.2× 更快。

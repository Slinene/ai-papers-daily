---
title: 'ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter
  Models on Consumer Devices'
title_zh: ESPA：消费级设备上由万亿参数模型驱动的高效安全个人助理
authors:
- Zhixuan Liu
- Ziyue Xu
- Yixing Zhang
- Zhuoyu Wu
- Yufan Deng
- Ruiyang Si
- Kewei Zhang
- Zhen Dong
- Yuqi Su
- Daquan Zhou
affiliations:
- DAGroup, Peking University
- Monash University
- UCSB
arxiv_id: '2612.29160'
url: https://arxiv.org/abs/2612.29160
pdf_url: https://arxiv.org/pdf/2612.29160
published: '2026-12-17'
collected: '2026-12-18'
category: Agent
direction: 端侧 Agent 高效推理与安全
tags:
- on-device inference
- MoE cache
- KV cache reuse
- RAG fusion
- privacy
- personal assistant
one_liner: 通过层级专家缓存、增量上下文与融合搜索，在笔记本/手机上本地运行万亿参数模型，解码提速 15 倍、首 token 延迟降至 0.1 秒内
practical_value: '- **本地个性化推荐 / Agent 的隐私架构**：LUMI 通过把 MoE 权重分层缓存到整个内存层级并预测 cache
  复用模式，可在消费级 GPU/手机上跑超出显存的 LLM；对需要端侧个性化推荐或敏感用户数据不出域的电商/广告场景，可直接借鉴该权重分布与 chunked token
  策略，降低本地部署门槛。

  - **多轮对话 / 搜索的缓存复用**：Log-Structured Context 增量复用历史 KV cache，避免重复 prompt 处理，把 follow-up
  首 token 从 3s 降到 <0.1s；多轮商品咨询、动态推荐解释等交互式 Agent 可用类似增量缓存结构，显著降低延迟。

  - **融合检索降低上下文开销**：FusedSearch 将多轮信息检索合并成单次有界操作，减少 6.3× 检索文本回传和 token 开销；在 RAG 推荐、知识增强排序或
  Agent 工具调用中，可以把多轮召回/搜索批量化，压缩上下文长度，提升吞吐并降低费用。'
score: 7
source: huggingface-daily
depth: abstract
---

动机：个人 AI 助手依赖云推理带来隐私风险，而在消费级笔记本电脑和手机上本地运行前沿大模型仍受限于内存与算力。核心洞察是：将输入 token 分块，并把模型权重分布到整个内存层级，比单纯依赖大模型推理常规分配的内存更能提升有效推理容量。

方法：ESPA 包含三个互补创新：
- LUMI：层级专家缓存引擎，支持模型规模超过设备原生内存时的 bit-exact 推理，通过计算与内存访问协同优化、数据移动与计算重叠、主动预测缓存复用模式提升吞吐；
- Log-Structured Context：增量缓存复用，消除多轮交互中的冗余上下文处理；
- FusedSearch：将多轮信息检索合并为一次有界操作，降低上下文开销与数据移动。
同时通过沙箱执行让用户授权访问敏感个人数据。

结果：在 24 GB GPU 笔记本上运行 1.6T 参数模型、在 12 GB 内存手机上运行 748B 参数模型，分别比先前本地系统支持的模型大 2.1 倍和 16 倍；解码速度比 oMLX 最高快 15 倍，多轮 follow-up 首 token 延迟从 3s 降至 0.1s 以内，返回模型的检索文本量减少 6.3 倍。

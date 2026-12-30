---
title: 'ZeroLattice: Running a 95B Language Model at 2M Context on a Single 32 GB
  RTX 5090'
title_zh: 'ZeroLattice: 在单张 32GB RTX 5090 上运行 95B 模型并支持 2M 上下文'
authors:
- Chafik Moucharaf
- Ashish Gupta
- Prayush Adhikari
affiliations:
- Encodex Research
arxiv_id: '2612.47041'
url: https://arxiv.org/abs/2612.47041
pdf_url: https://arxiv.org/pdf/2612.47041
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM 推理引擎优化
tags:
- LLM Inference
- Model Compression
- KV Cache
- MoE
- CUDA
- Speculative Decoding
one_liner: 在单张 32GB 消费级 GPU 上以 320+ tok/s 跑 95B 模型，无 offload，支持 2M 上下文
practical_value: '- **本地化 Agent 部署**：ZeroLattice 证明可在 32GB 消费级 GPU 上跑 95B 模型并保持 320+
  tok/s，适合电商/推荐 Agent 团队用本地模型替代昂贵 API，降低推理成本和数据隐私风险。

  - **长上下文用户建模**：采用 2-bit 稀疏 KV 压缩 + hugepage/NVMe tier 实现 2M token 上下文驻留，可支撑超长用户行为序列、会话历史或产品知识库的
  Agent 推理。

  - **投机解码生产化**：用压缩版 draft model 并采用精确 recurrent rollback，保证生成与完整模型 bit-exact，避免业务结果错误；这种
  draft+rollback 设计可直接用于搜索推荐 Agent 的实时解码加速。

  - **MoE 优化视角**：该工作指出非 MoE 部分（dense mixers, attention 等）占整 token 读字节的 87.7%，提示在优化
  MoE 推荐/广告模型时不能只压缩专家，需关注常规层和内存带宽。'
score: 7
source: arxiv-cs.CL
depth: abstract
---

动机：95B 参数的混合架构模型（32 个 GDP 线性循环层 + 8 个 DSA 注意力层 + 512 个 MoE 专家）原生 4-bit 需要 58GB VRAM，超出 RTX 5090 的 32GB。offload 到系统内存后 decode 速度暴跌至 3.3 tok/s。单纯压缩 MoE 专家用处不大，因为每个 token 读取的字节中 87.7% 来自非 MoE 部分；同时 Python 开销、KV cache 增长和循环状态回滚也是瓶颈。

方法关键点：ZeroLattice 是一个 C++20/CUDA 引擎，实现零权重 offload。核心包括：混合精度压缩；双流执行；快速词表筛选；2-bit 稀疏 KV 压缩并借助 Linux hugepage 和 NVMe 分层；压缩版投机 drafter 配合精确循环状态回滚，保证输出 bit-exact。

结果：在出厂时钟下，单卡解码 320–333 tok/s（比 llama.cpp 快 1.58–1.64 倍），prefill 10k tok/s，bit-exact 代码编辑 1830 tok/s，支持 2M token 单卡上下文。公开基准：AIME 2025 得分 93.33%，LiveCodeBench v6 得分 89.33%，SWE-bench Verified 首轮 39/50（重试 41/50），25 分钟 soak 完成 3382 个零错误请求。

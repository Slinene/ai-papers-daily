---
title: 'Bifocal: Decoupled Near-Private and Far-Shared KV Drafting for Long-Context
  Speculative Decoding'
title_zh: 双焦：解耦近端私有与远端共享 KV 的投机解码
authors:
- Jikai Wang
- Mingliang Zhang
- Haolin Chu
- Zixv Jiang
- Tianyu Liu
- Jiacheng Li
- Jianchao Tan
- Fengcun Li
- Jiaqi Zhang
- Kefeng Zhang
affiliations:
- Meituan LongCat Team
arxiv_id: '2612.47059'
url: https://arxiv.org/abs/2612.47059
pdf_url: https://arxiv.org/pdf/2612.47059
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 长上下文投机解码 KV 优化
tags:
- Speculative Decoding
- KV Cache
- Long Context
- GQA
- MLA
- Drafter
one_liner: 用 O(1) 私有近端环与零拷贝目标远端 KV 结合，将长上下文草稿 KV 降低 99.6%-99.9% 且保持高接受率
practical_value: '- 长上下文在线 LLM 服务（如 Agent 长对话、工具调用历史、长用户序列）中，可把 drafter 的注意力分为近端私有环（sink
  + recent）和远端共享目标 KV：远端由目标某一层 attention mass 选择 top-N 槽位，zero-copy 读取，不复制全历史。这直接减少
  drafter GPU 内存占用，保持并发能力。

  - 在 GQA 目标上混合私有 draft KV 与冻结 target KV 会导致远端注意力饥饿；使用 shared-anchored residual 对齐：将
  target key/value 逆 RoPE 后通过每头适配器投影作为基，近端在基上加零初始化残差（α=0 起步），可避免最终层 far attention
  mass 崩溃（从 1.23% 提升到 24.03%）。该对齐思路可复用于任何需要融合异构 KV 源的场景。

  - 工程上值得借鉴：用 Triton kernel 把远端 key 变换、late value projection、online log-sum-exp merge
  融合，比 host offload 快 7.6 倍；远端子集选择可以缓存索引并每 s 轮刷新，选择延迟从 0.20ms 降至 0.05ms。适用于自研推理引擎优化。

  - 只对近端 ring 做 KV 初始化，远端留在已填充的目标缓存中，使 128K prefill 后的 drafter 初始化从 75-85ms 降至 2.38ms；对长
  prompt 的在线生成场景（如搜索结果摘要、多轮 Agent 响应）有明显收益。'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

## 动机
长上下文 speculative decoding 中，drafter 的 KV 缓存成为服务瓶颈：Qwen3-8B 的 5 层 GQA drafter 在 128K 序列需 2.50 GiB 私有 KV，占目标模型 KV 的 13.9%；在 MLA/混合线性注意力目标上，全量 draft KV 甚至超过 target 自身状态（如 Kimi-Linear 上达 2.49×），挤占 GPU 并发或被迫 offload 到 host 增加传输。滑窗注意力 O(1) 内存但丢弃远端证据，接受率低。需要一个既保远端检索又限制私有内存的方案。

## 方法关键点
- **BIFOCAL 架构**：将 drafter 注意上下文分为三部分：O(1) 私有近端环（16 sinks + 512 recent）、共享远端槽（最多 496，由目标某一层 attention mass 选择，直接 zero-copy 从目标 GPU KV 读取）、draft block。私有存储固定，远端只读不复制，总窗口 ≤1024+γ。
- **MLA 目标**：drafter 直接共享压缩 latent 布局，私有 KV 仅 1.74 MiB/请求。
- **BIFOCAL-ANCHOR (GQA)**：解决 GQA 下未对齐私有近端 KV 与目标远端 KV 混合导致的远端注意力饥饿（Naive JointLSE 最终层 far mass 仅 1.23%/4.19%）。用逆 RoPE + 每头适配器把目标 KV 投影为共享基，近端在该基上添加零初始化残差（αK/αV），保证训练初期子空间对齐。
- **工程优化**：融合 Triton kernel 在寄存器完成 key 变换、attention 后 value 投影、online log-sum-exp merge，避免 host 传输；信号缓存与 refresh stride 降低选择开销；只初始化近端 ring，减少 prefill 后启动延迟。

## 关键结果
- **LongCat-Flash-Lite (MLA)**：5-Bench acceptance 5.64 最高，私有 draft KV 1.74 MiB（减 99.9%），PublicLong-64 并发 96 请求 12,281 tok/s（1.60× Target AR），超过 GPU HiDraft（B=72）和 host HiDraft。
- **Qwen3-4B/8B (GQA)**：BIFOCAL-ANCHOR 5-Bench acceptance 2.61/2.65，超过全历史 HiDraft (DSpark) 2.56/2.59，私有 KV 10.31 MiB（减 99.6%）；128K KV 初始化 2.38 ms vs 75-85 ms；在 141 GiB/80 GiB 内存预算下保持全 AR 并发。
- **消融**：near residual 和 target-layer selector 均必要；s=4 几乎不减接受率，选择延迟降 4 倍。

## 最值得记住的一句话
长上下文投机解码无需复制全历史：用 O(1) 私有近端环 + 目标缓存中选出的远端槽，并在 GQA 上通过共享锚残差对齐子空间，即可同时获得高接受率与高并发。

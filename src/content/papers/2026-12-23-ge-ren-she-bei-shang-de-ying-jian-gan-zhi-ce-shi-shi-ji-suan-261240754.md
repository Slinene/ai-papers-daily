---
title: 'Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices'
title_zh: 个人设备上的硬件感知测试时计算规划
authors:
- Sneha Deshmukh
affiliations:
- Datta Meghe College of Engineering, India
arxiv_id: '2612.40754'
url: https://arxiv.org/abs/2612.40754
pdf_url: https://arxiv.org/pdf/2612.40754
published: '2026-12-23'
collected: '2026-12-30'
category: Reasoning
direction: 硬件感知推理成本建模与规划
tags:
- Test-Time Scaling
- Hardware-Aware
- Inference Cost Model
- Reasoning Models
- Apple Silicon
- Majority Voting
one_liner: 在 Apple Silicon 笔记本上验证推理成本，提出硬件探针+三步成本模型，实现不超时的测试时计算资源配置
practical_value: '- 不要直接套用云端 serving 的 scaling law（如 Kinetics）到端侧/边缘设备；它们忽略权重读取，会高估并行采样成本、低估总耗时，导致实际超时。在手机、笔记本、边缘盒子部署推理模型做实时推荐或
  Agent 决策时，应先实测硬件带宽。

  - 用简单的三项逐步成本模型（计算、权重读取、KV cache 读取）+ 约2分钟硬件探测即可校准，预测解码速度误差 7.5-18.8%，比带宽 roofline
  好 2-4 倍。可将类似方法作为线上推理资源规划模块，为不同设备实例动态选择模型大小、CoT 长度或采样数。

  - 并行采样的成本并非线性：8个并行样本只花费 2.7-6.1x 单样本，因此在端侧可更积极使用自我一致性/投票作为质量提升手段；但在需要深度推理的任务上，同等时间下增大模型或延长推理往往优于多数投票，规划器应优先分配预算给
  model scale 或 reasoning tokens。

  - 预测总耗时若只建解码模型会忽略 prompt 读取和答案提取时间，工程上需留出固定 overhead 项或增加余量，避免实际超时。'
score: 6
source: huggingface-daily
depth: abstract
---

动机：推理模型在测试时花费更多计算能提升准确率，但如何分配计算（更大模型、更长思维链、多点采样投票）需要成本模型；现有成本模型（如 Kinetics）针对 large-batch serving，忽略权重读取，不适合个人设备。

方法关键点：在 Apple Silicon 笔记本电脑上测试 Qwen3 和 DeepSeek-R1-Distill（0.6B-14B）共 11 个配置，分析不同 test-time scaling 方式的实际耗时。提出三项逐步成本模型（计算、权重读取、KV cache 读取），通过约两分钟硬件探测实现设备迁移，并在预注册规则下评估规划器。

关键结果：八个并行采样成本仅为单次采样的 2.7-6.1 倍，而不是 8 倍；在 MATH-500 和 GPQA-Diamond 上，同等 wall-clock 时间下，多数投票是 Qwen3 最差的时间利用方式，更大模型或更长推理能回答更多问题。硬件探针在 3 台未见 Mac 上预测解码速度平均误差 7.5-18.8%，比带宽 roofline 好 2-4 倍。预注册测试中，规划器在 unseen 8GB 笔记本上的选择平均满足所有时间限制，而 Kinetics 风格成本模型选择的配置在两个主要限制上超时 44-49%。预测总耗时与实测误差 1.5%，部分因为解码时间高估 13-17% 抵消了模型未计入的 prompt 读取和答案提取时间。

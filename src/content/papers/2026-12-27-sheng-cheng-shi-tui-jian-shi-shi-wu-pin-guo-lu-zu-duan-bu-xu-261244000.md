---
title: 'Blocking Is Not Enough: Real-Time Item Filtering for Generative Recommendation'
title_zh: 生成式推荐实时物品过滤：阻断不够，还需修复搜索与语义 ID
authors:
- Jie Li
- Dudu Luo
- Jiayang Niu
- Ke Deng
- Yongli Ren
affiliations:
- Independent Researcher
- University of Southern Queensland
- RMIT University
arxiv_id: '2612.44000'
url: https://arxiv.org/abs/2612.44000
pdf_url: https://arxiv.org/pdf/2612.44000
published: '2026-12-27'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · Semantic ID
tags:
- Generative Recommendation
- Semantic ID
- Beam Search
- Item Filtering
- Real-time Filtering
- Codebook
one_liner: 用购买份额表修正 beam search 分支分数，并按用户偏好构建 codebook，将末位 ID 改为查表，提升过滤召回
practical_value: '- 实时过滤不要只剪枝：给每个 item 存购买次数或热度份额，beam search 中用「分支概率 × 分支内最佳可用 item
  的份额」重新排名。filter 只决定读哪些 item，无需重训，切换成本几乎为零。

  - 想省解码位置，可构建按用户偏好聚类的 semantic codebook：让同一 group 的 items 受众一致，group 内选择就不依赖用户，末位
  digit 直接查表，省掉约 2/3 decoder positions（21 vs 61）。

  - 上线路径友好：冻结已部署 encoder，只新增一个小 decoder 写前两位，原 head 继续服务无过滤流量，不影响旧链路；表可离线从 purchase
  log 更新。

  - 先做诊断：若你的 backbone 类似 EAGER 多 decoder/极小 group 本身不丢 beam，或商品选择高度个性化（如系列续集），该方法不适用；建议先计算
  group 内用户互信息 I(U;I|G)，值大就谨慎使用。'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

**动机**
生成式推荐把 item 表示为 semantic ID，逐 digit 生成并用 beam search 返回列表。生产环境常遇到实时 filter：售罄、下架、价格区间、营业时间等。现有 blocking 只删除无可用 item 的分支，但分支分数仍包含不可用 item 的概率，导致 beam 被“死分支”占据，好 item 提前丢失。例如 TIGER 在 Amazon Sports 90% takedown 时 blocking Recall@10 仅 7.00%，而同一模型接近穷举搜索可达 9.79%。

**方法关键点**
- **购买份额表**：每个 item 存训练期购买次数，分支内归一化得到 share；搜索时分支得分 = 模型分支概率 × 分支内最佳可用 item 的 share。filter 只决定读哪些 item，零重训。
- **BADGER codebook**：证明共享表误差下界等于 group 内剩余用户信息 I(U;I|G)，于是按“相同用户想要的 item 聚成 group”构建 semantic ID；末位 digit 不再解码，直接查表。
- **第二 head**：冻结已部署 encoder，新增小 decoder 写 class/group 前两位；原 head 不变，可继续服务无过滤流量。
- **搜索成本**：beam 20 时只需 21 个 decoder positions，而原 4 位 ID 需 61 个。

**关键结果**
在 3 个数据集、6 个单 decoder backbone、5 种 filter 共 90 个设置中，BADGER 的 Recall@10 全部高于 blocking（79 个显著）；90% takedown 时平均提升 17–33%，无过滤时提升 8–21%。仅用购买份额表在现有 ID 上也能修复大部分损失：TIGER 90% takedown 从 7.00 提升到 9.62，接近穷举 9.79。与 text codebook 相比，BADGER 在末位查表时 Recall@10 高 7–13%。EAGER 等多 decoder 或极小 group 的 backbone、以及系列续集等高度个性化品类不适用，建议先用 I(U;I|G) 诊断。

**最值得记住的一句话**
要让生成式推荐扛住实时过滤，必须同时修正搜索分数和 semantic ID 的受众一致性：表修搜索，codebook 省解码并突破原模型上限。

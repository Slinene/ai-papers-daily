---
title: 'MoRA-World: A World Robots Can Practice In'
title_zh: MoRA-World：结合视频生成与3D引导的机器人混合神经模拟器
authors:
- Ye Fang
- Shuai Yang
- Xin Ma
- Yixuan Li
- Dongzhou Cheng
- Gengxiong Zhuang
- Weizhi Xue
- Taoran Yi
- Owen Cheng
- Xingwu Zhang
arxiv_id: '2612.40964'
url: https://arxiv.org/abs/2612.40964
pdf_url: https://arxiv.org/pdf/2612.40964
published: '2026-12-23'
collected: '2026-12-25'
category: Other
direction: 机器人世界模型 · 仿真策略学习
tags:
- World Model
- Video Generation
- Sim-to-Real
- Policy Learning
- Data Augmentation
- Robotics
one_liner: 融合视频生成与显式3D引导构建世界模型，用OMP从单次演示扩增数据，实机成功率18%→66%
practical_value: '- 混合生成式世界模型思路可迁移到用户/环境模拟器：在推荐或Agent离线评测中，用视频生成+显式3D/规则约束（对应业务中的用户行为图、商品知识图谱）构建可控、可交互的模拟环境，比纯LLM自由生成更稳定。

  - OMP的“One → Many → Photorealistic”数据扩增链路可用于稀有场景样本增强：用 coding agent 把单条演示/日志解析为可重放程序，再改变布局或参数批量生成逼真训练样本，适合长尾推荐和异常case补全。

  - 3D viewpoint memory 的“回访保持场景一致性”机制值得借鉴：在多轮交互Agent中用外部记忆缓存关键状态/视觉特征，避免长程生成中的漂移或细节丢失。

  - 蒸馏至4步去噪实现24fps实时交互：对需要实时响应的生成式推荐/对话Agent，可采用少步扩散或自回归蒸馏，平衡生成质量与延迟。'
score: 6
source: huggingface-daily
depth: abstract
---

**动机**：真实机器人训练受硬件成本与场景重置限制，难以大规模并行采集数据。  
**方法**：MoRA-World 将视频生成与显式3D引导（投影夹爪轨迹到完整仿真场景）结合，接受初始图像与动作，渲染同步头/腕视图。基于 MiniMax H3 视频模型，在7个机器人平台与人类手部的5175小时操作视频上预训练，通过共享动作空间实现跨具身控制；3D视角记忆保持重访场景细节。模型改造为因果自回归生成并蒸馏至每视频块4步去噪，支持24fps VR遥操作。闭环评估中策略作用于渲染视图，物理引擎更新场景。策略学习提出 OMP：coding agent 将单一演示转化为任务程序，针对新布局规划并在失败后重规划；仿真验证的轨迹与 MoRA-World 渲染观测配对。  
**结果**：在3个桌面任务和2个移动任务上，用 OMP 数据训练或微调后，真实机器人平均成功率从基线的18%提升到66%。

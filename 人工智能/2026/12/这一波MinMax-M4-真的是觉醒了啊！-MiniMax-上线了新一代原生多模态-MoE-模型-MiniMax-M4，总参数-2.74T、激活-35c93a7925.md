---
title: "这一波MinMax  M4 真的是觉醒了啊！\n\nMiniMax 上线了新一代原生多模态 MoE 模型 MiniMax M4，总参数 2.74T、激活 66B、支持 1M 上下文，核心目标是在算力受限下..."
source: "Berryxia.AI(@berryxia)"
category: "人工智能"
score: 86
published: "2026-12-04T12:17:09+08:00"
link: "https://x.com/berryxia/status/2128705142069567643"
tags: ["MiniMax M4", "2.74T参数", "1M上下文"]
---

# 这一波MinMax  M4 真的是觉醒了啊！

MiniMax 上线了新一代原生多模态 MoE 模型 MiniMax M4，总参数 2.74T、激活 66B、支持 1M 上下文，核心目标是在算力受限下...

MiniMax 发布原生多模态 MoE 模型 M4，总参数2.74T、激活66B、支持1M上下文并开源权重。

[阅读原文](https://x.com/berryxia/status/2128705142069567643)

## 内容

这一波MinMax M4 真的是觉醒了啊！  
  
MiniMax 上线了新一代原生多模态 MoE 模型 MiniMax M4，总参数 2.74T、激活 66B、支持 1M 上下文，核心目标是在算力受限下继续拉高开源权重模型的智能上限，开发者可以直接用 Flash 级价格调用前沿规模模型，不用再被单一芯片生态和高昂推理成本锁死。  
  
技术报告已发布在 [github.com/MiniMax-AI/Min…](http://github.com/MiniMax-AI/MiniMax-M4)（开源权重随后放出），API、M Plan 与 MiniMax Code 同步上线。  
  
定价为输入 $0.80/M、输出 $3.10/M、缓存读取 $0.05/M，按 95% 缓存命中和 100:1 输入输出比折算，综合成本低至 $0.1173/M，输出速度 100 TPS。  
  
具体能力上：  
1. 架构降 HBM 依赖：引入 MiniMax Sparse Attention 2（MSA2）与 MFlashKV，支持把运行时 KV Cache 直接卸载到 SSD 且不损延迟。  
  
在华为昇腾 Ascend 950DT 上，单芯解码吞吐达 1,589 tps、单用户 100 tps，吞吐高于不少跑在 GB300 上的更小开源模型。  
2. 训练策略升级：RL 阶段采用 scale-out-then-scale-in 路径，先跨集群并行训练领域专家模型，再经 MOPD（多教师在线策略蒸馏）收敛为统一模型。  
  
3. 基准表现突出：覆盖编程、Computer Use、芯片设计、金融及 3D/游戏/视频工作流，在 FrontierCode-AA 2.0（33.0）、Code Arena WebDev（1725）、Agent Arena（1194）、OSWorld v2.1（80.0）、Finance Agent v2（66.7）、Razavi-Bench（94.3）等开源模型评测中均领先同侪。  
  
过去跑 2T+ 级模型几乎绑定单一高端 GPU 和大 HBM，M4 通过模型与系统深度协同把门槛打了下来。  
  
对重度 Coding 与长程 Agent 开发者、高缓存复用场景，以及关注国产算力或开源底座二次开发的团队最友好。

![Tweet Image](https://pbs.twimg.com/media/HYqt80TbgAA7_yJ.jpg)

![MiniMax (official)](https://pbs.twimg.com/profile_images/1875100548535574529/VxHk9HyU_normal.jpg)

MiniMax (official)@MiniMax\_AI

Introducing MiniMax M4: Scaling Intelligence Under Compute Constraints  
  
2.74T parameters. 66B active. 1M context.  
  
Beyond a Single Chip Ecosystem. A fundamentally new architecture that reduces HBM dependence and unlocks more computing power across diverse hardware ecosystems.  
  
A New Frontier in Open-Weight Intelligence. Advancing capabilities across software engineering, professional knowledge work, AI self-improvement, chip design, finance, computer use, and creative workflows - from 3D modeling and game development to video production.  
  
Frontier Scale, Flash Economics. 100 TPS at $0.8/M input and $3.1/M output.  
  
Built to tackle your hardest problems - or become the foundation of your own frontier model.  
  
Open weights to follow.   
Intelligence with Everyone.  
  
API: [platform.minimax.io/docs/pricing/o…](https://platform.minimax.io/docs/pricing/overview)  
M Plan: [minimax.io/m-plan](https://www.minimax.io/m-plan)  
MiniMax Code: [code.minimax.io/about](https://code.minimax.io/about)  
Tech Blog: [github.com/MiniMax-AI/Min…](https://github.com/MiniMax-AI/MiniMax-M4)

![Tweet Image](https://pbs.twimg.com/media/HYn7NEBXcAAeqyP.jpg)![Tweet Image](https://pbs.twimg.com/media/HYn7NEIXUAAr0il.jpg)![Tweet Image](https://pbs.twimg.com/media/HYn7NFdW8AAMm7T.jpg)

[🔗 View Quoted Tweet](https://x.com/MiniMax_AI/status/2128508504067436763)

💬1🔄0❤️2👀308📊1

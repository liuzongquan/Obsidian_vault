---
title: "OpenBMB 发布 MiniCPM-V 4.7\n\n首个能在手机本地流畅运行、且不牺牲性能的开源 MoE 多模态模型，35B-A3B 参数，在 iPhone 17 Pro Max 上仅占 3 GB 内..."
source: "meng shao(@shao__meng)"
category: "综合"
score: 85
published: "2026-10-14T10:48:23+08:00"
link: "https://x.com/shao__meng/status/2110201021859602476"
tags: ["MiniCPM-V", "MoE", "手机本地运行"]
---

# OpenBMB 发布 MiniCPM-V 4.7

首个能在手机本地流畅运行、且不牺牲性能的开源 MoE 多模态模型，35B-A3B 参数，在 iPhone 17 Pro Max 上仅占 3 GB 内...

OpenBMB 发布 MiniCPM-V 4.7，35B-A3B MoE 多模态模型，3GB 内存即可手机本地运行。

[阅读原文](https://x.com/shao__meng/status/2110201021859602476)

## 内容

OpenBMB 发布 MiniCPM-V 4.7  
  
首个能在手机本地流畅运行、且不牺牲性能的开源 MoE 多模态模型，35B-A3B 参数，在 iPhone 17 Pro Max 上仅占 3 GB 内存，解码速度 13+ tokens/s  
[huggingface.co/collections/op…](https://huggingface.co/collections/openbmb/minicpm-v-47)  
  
# 两项关键技术需要关注  
  
1. LES（前瞻专家调度），让 35B 模型装进 3GB 内存  
这是最核心的工程突破。原理并不神秘：MoE 模型的专家权重不必全部驻留内存，可以放在闪存里按需加载，但随机加载会造成明显卡顿。LES 通过跨层路由预测（预判下一层会用到哪些专家并提前加载，同时优先计算已在内存中的专家）把加载停顿大幅压低，配合量化和存储布局优化，在真实设备上取得约 5 倍加速。这本质上是把瓶颈从“内存容量”转移到了“闪存带宽 + 预测命中率”，属于系统层面的创新而非模型结构创新。  
  
2. SRFT（自回放微调），解决定制化时的灾难性遗忘  
面向开发者的微调方案，思路相当优雅：微调窄任务前，先让模型自己为一批覆盖原有能力的通用 prompt 生成回答，经拒绝采样筛选后，以 Task:Replay = 4:1 混入任务数据做普通 SFT。训练流程完全不变，只改数据。关键洞察在于标签必须 on-policy（来自模型自身的分布）；消融实验显示，同样的数据量，自生成标签把通用能力退化压到 1.58 分，外部标签只能压到 5.58。跨四个模型验证，遗忘降低 80%–99%，任务性能基本无损。

![Tweet Image](https://pbs.twimg.com/media/HUjwnKmaYAA72hM.jpg)

![OpenBMB](https://pbs.twimg.com/profile_images/1503637999535284230/ZflGAHZW_normal.jpg)

OpenBMB@OpenBMB

🎬 35B MoE multimodal AI. On your phone. With just 3GB of memory. 🤯  
  
This is MiniCPM-V 4.7 in action: reading real-world signs, planning around constraints, parsing complex documents, and reasoning over visual data.  
  
Powered by LES (Lookahead Expert Scheduling), the 35B-A3B model brings efficient MoE inference to mobile devices, while the lightweight 1B variant delivers capable multimodal understanding on resource-constrained hardware.  
  
🛠️ With Self-Replay Fine-Tuning (SRFT), developers can customize models for new tasks while maintaining general performance.  
  
From iOS to Android, MiniCPM-V 4.7 makes powerful multimodal AI more practical to run locally.  
  
Try it �[github.com/OpenBMB/MiniCP…](http://github.com/OpenBMB/MiniCPM-V)Qlr[huggingface.co/collections/op…](http://huggingface.co/collections/openbmb/minicpm-v-47)KGhymw  
Self-Replay Fine-Tu[openbmb.cn/en/blog/self-r…](http://openbmb.cn/en/blog/self-replay-fine-tuning)reRCtW

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2109995895274274816/vid/avc1/1920x1080/t_h2MyA1OOcnrGpt.mp4?tag=29)

[🔗 View on Twitter](https://x.com/OpenBMB/status/2109996566702633310/video/1)

[🔗 View Quoted Tweet](https://x.com/OpenBMB/status/2109996566702633310)

💬1🔄0❤️2👀361📊1

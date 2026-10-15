---
title: "Modal ARR 过 $1B、D 轮融资 $750M、投后估值 $15.75B\n\n恭喜 @modal 团队！\n\n再重温一下 Modal 团队发布的「GPU 术语手册」，对整个 GPU 技术栈的讲述真..."
source: "meng shao(@shao__meng)"
category: "技术工程"
score: 82
published: "2026-10-15T11:58:48+08:00"
link: "https://x.com/shao__meng/status/2110581130806382765"
tags: ["Modal", "ARR破10亿", "D轮融资"]
---

# Modal ARR 过 $1B、D 轮融资 $750M、投后估值 $15.75B

恭喜 @modal 团队！

再重温一下 Modal 团队发布的「GPU 术语手册」，对整个 GPU 技术栈的讲述真...

转述Modal ARR突破10亿美元、完成7.5亿美元D轮融资，投后估值157.5亿美元。

[阅读原文](https://x.com/shao__meng/status/2110581130806382765)

## 内容

Modal ARR 过 $1B、D 轮融资 $750M、投后估值 $15.75B  
  
恭喜 [@modal](https://x.com/modal) 团队！  
  
再重温一下 Modal 团队发布的「GPU 术语手册」，对整个 GPU 技术栈的讲述真的很易懂，推荐！

![Tweet Image](https://pbs.twimg.com/media/HUpJhn9b0AAb857.jpg)

![meng shao](https://pbs.twimg.com/profile_images/2009826888072736772/faZAxCvC_normal.jpg)

meng shao@shao\_\_meng

Modal [@modal](https://x.com/modal) 这份「GPU 术语手册」做的太友好了，它把整个 GPU 技术栈拆成四个相互勾连的层面：设备硬件、设备软件（执行模型）、主机软件（驱动与工具链）、性能分析，每个词条都密集交叉链接，既可以按需查阅单个术语，也可以从头到尾线性通读。  
  
理解这份手册从「CUDA」开始，CUDA 有三重含义：一种设备架构、一个并行编程模型、一个软件平台。这份手册的四个章节恰好分别展开这三个含义加上性能分析。  
  
GPU Glossary 四个章节：  
1. 设备硬件：GPU 的物理解剖 - CPU 用复杂核心避免延迟，GPU 用海量简单线程隐藏延迟  
2. 设备软件：CUDA 的执行模型 - 线程层级、内存层级、硬件三层严格同构，程序员亲手管理内存  
3. 主机软件：驱动、工具链与库 - Runtime 包着 Driver，闭源库拿来即用，CUTLASS 一系负责构造自己的 kernel  
4. 性能分析：完整诊断链 - 定瓶颈 → roofline 定性 → 利用率定位 → warp 机制 → 访存模式 → 资源约束  
  
这三句总结很到位  
GPU 的本质是“单周期切换海量简单线程来隐藏延迟”；编程的本质是“沿线程-内存-硬件的同构层级，把数据在正确的层级间搬运，把算术强度做到岭点以上”；性能工程的本质是“沿诊断链逐层定位，用 Little 定律算够并发，不为中间指标（如占用率）本身而优化。  
  
[modal.com/gpu-glossary](https://modal.com/gpu-glossary)

![Tweet Image](https://pbs.twimg.com/media/HTTNW9UbEAASNnl.jpg)

[🔗 View Quoted Tweet](https://x.com/shao__meng/status/2104532854629957951)

💬3🔄0❤️2👀339📊3

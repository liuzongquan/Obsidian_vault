---
title: "Claude仅用3天撬开英伟达20年的CUDA护城河？藏在Anthropic路演里的芯片变局"
source: "AI前线"
category: "人工智能"
score: 85
published: "2026-11-11T17:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669362&idx=1&sn=e726dc471a1f3571e6699da8f0d0a717"
tags: ["Claude Mythos", "CUDA迁移", "三天移植"]
---

# Claude仅用3天撬开英伟达20年的CUDA护城河？藏在Anthropic路演里的芯片变局

Anthropic路演披露Claude Mythos预览版约三天自主完成GPU内核迁移，使模型跑通AMD GPU推理。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669362&idx=1&sn=e726dc471a1f3571e6699da8f0d0a717)

## 内容

原创 四月 2026-11-11 17:05 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f0182408&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm4cUnujcIiaIhGrmbI0GWvAekrd2Io24Ne1J50bZeNicfeDTeaKFaTdyabTLicBFcRFqJF09o4FWo61MSf6ObdGx1iaf9NVmLNKAxE%2F0%3Fwx_fmt%3Djpeg)

从12个月压缩到3天，Mythos跨芯片自研内核实录

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03422ae6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm4pyqfBJCZCoTKibOdTj7jDgnooicvTJ3BWrpqYMjt0qEFo5vv6NeAcunb6iaKgV1M2mpdGIjyZYGicwiasHaJ9081k0CGfrMEDVDq0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者 | 四月

计算产业半个世纪的历史反复证明：最难被逾越的工业壁垒，往往不是硅片本身的物理极限，而是数以万计的工程师长期积累的技术经验、海量存量代码，以及由此形成的高昂迁移成本。英伟达耗时近二十年搭建的 CUDA 帝国就是最生动的例子。

然而，这道看似坚不可摧的防线，正因它的产物——大模型而开始动摇。

11 月 11 日消息，Anthropic 在其最新的 IPO 路演中，披露了一个极具标志性的工程突破：其前沿模型 Claude Mythos Preview 仅耗时约三天，就在基本没有人工干预的情况下，自主完成了核心 GPU 底层计算内核（Kernels）的代码移植与重写，成功让 Claude 模型在 AMD 旗舰 GPU 上跑通了关键推理环节。

按照 Anthropic 的工程历史经验，**将大模型适配到一款全新的异构芯片平台，过去通常意味着数十名顶级编译器与高性能计算工程师，长达 6 到 12 个月的攻坚周期**。

“英伟达的 CUDA 护城河已经不复存在”，硅谷投资人 Marcelo P. Lima 在 X 上直言不讳。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=340b7a7e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm5h5aicGPic4dWkaQyqjXIzy6icqU40oWSFCe05pA5z9s8R9mBWN1R3EIxghlIUEFk4BzyzvXUb0fQ9ib55PdHXkBjz851HicWsVWKI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一论调迅速引爆了整个行业的分歧。持审慎态度的工程师指出，跑通**部分推理算子，**与**支撑万卡集群在大规模生产中稳定运行**，中间依然隔着巨大的工程鸿沟。但敏锐的观察者看到的，却是一个更为深刻的变革趋势：**当大模型开始具备向下重写系统软件的能力，过去以“人类工程劳动力”为代价构筑的兼容性门槛，正在被智能本身的自动化推演迅速压平。**

三天，Claude 搞定了GPU 内核迁移

在 Anthropic 的 IPO 路演中，联合创始人兼首席算力官 Tom Brown 专门用了一整块篇幅介绍**公司的算力战略**。

**“如何让同一个前沿 AI 模型顺畅运行在不同厂商的物理芯片上”，**他开篇就切入了一件在过去被整个行业视作高壁垒的难题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b4b4285&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm6Sia4OlRsib0KDy2qQYVmunfAGTsV1L0ZeyvmZQRJsp59iasic9O5ic9zIeFiaOdkGbviakkW68LZg1vrQVeiamcVoJqVibf6dlChZV8QU%2F640%3Ffrom%3Dappmsg)

传统模式下，每引入一种新的芯片架构，企业都需要**自下向上**重写一整套系统工程：适配底层计算内核、重构推理软件栈、排查微架构兼容性，并进行极为繁琐的性能优化。即使竞品的物理算力与显存配置足够出色，**也不意味着原本针对英伟达 GPU 编写的代码能够直接迁移**。

对于一家必须持续训练和部署顶尖大模型的实验室而言，这种迁移既极度耗费时间，也需要耗费大量稀缺的高性能计算专家。

但今年，Anthropic 决定换一种打法。

Tom Brown 在路演中透露，**公司在首次接入 AMD GPU 时**，让 Claude Mythos Preview 直接参与了这项工程任务。执行的结果出乎团队的意料：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c7e95f38&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm7rYvAACOErv5k7wkTicNt9VxbQXictgnia97Kl6n1FAJJYSFgRicdxJceGSicsxdABMSmKVnebys8ckP7goMVfURnDcj5FxA2vbzSk%2F640%3Ffrom%3Dappmsg)

“在基本无需人工干预的情况下，仅仅用了三天时间，我们就在 AMD 上成功运行了 Claude。整个过程中，几乎 100% 的底层内核都是由 Claude 独立移植或编写的。”

这里的 **GPU Kernel（底层计算内核）**，是直接运行在图形处理器硬件单元上的底层微程序（算子）。在大模型的实际运行中，诸如大规模矩阵乘法、注意力机制（Attention）计算以及各类激活与归一化操作，**全部依赖这些内核程序的高效执行**。

问题在于，针对英伟达 CUDA 环境深度优化的内核代码，绝不可能在 AMD GPU 上直接达到满血状态。两家芯片的微架构设计存在本质差异：

• **线程调度单位不同**：英伟达以 32 线程的 Warp 进行调度，AMD CDNA 架构则采用 64 线程的 Wavefront，这会导致分支预测和掩码计算逻辑需要全面调整；

• **内存层次与寄存器约束**：片上共享内存（Shared Memory / LDS）的组织结构、寄存器堆容量以及访存冲突机制各不相同。算子代码稍有偏差，就会引发严重的流水线停顿或显存溢出。

换句话说，Anthropic 让 Mythos 接手的，不是简单的应用层代码格式转换，而是**直接决定物理计算效率的核心工程。**

这项实验还有一个颇具画面感的细节。

早在今年 7 月，Tom Brown 就曾在 AMD 的 Advancing AI 大会上向苏姿丰介绍过这项早期尝试。当时 AMD 为 Anthropic 提供了一台**最新的 MI355X 服务器**，Anthropic 工程师原本预计调试过程会极其复杂。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f5c9ea6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm5Py5K2ibsI6Rn5Z7Dg8ah8dwibGvAs8VT17ZRepvjWgSHLNaWibm6PoVeyYYU6iae0uxdzGWtuU8CicKiap5NIiaH7aKydyt2gU1eUno%2F640%3Ffrom%3Dappmsg)

结果，一名工程师直接将机器控制接口接入 Claude，给它布置了硬件适配任务。随后，工程师让系统在周末无人值守的情况下持续运行。周一回到办公室查看监控时，工程师惊讶地发现，**模型在新硬件上的性能曲线已经在 AI 的自主调优下稳步攀升**。

如今，这项工程探索被正式写入了 IPO 路演的核心材料。

当然，从严谨的技术维度来看，三天完成的并非整个系统端到端的全部重写。根据路演图表附注，Mythos Preview 实际达成的指标是：**让某款 Claude 模型的提示词处理阶段（Prefill），在配备 288GB HBM3E 显存的 AMD Instinct MI355X 上达到了可用性能。**

在大模型推理中，Prefill 阶段负责并行吞吐输入的全部上下文提示词并建立 KV 缓存，属于**高度计算密集型任务**；而后半段逐字生成的 Decode 阶段，则更加**依赖多卡互联带宽与极低的网络通信延迟**。Anthropic 并没有在路演中公布具体的吞吐量基准测试与性能损耗对照。

当“生态壁垒”被 Agent 抹平

要理解这项实验的深层杀伤力，首先必须看清英伟达 CUDA 护城河的底层支撑。

CUDA 诞生于 2006 年。在过去的二十年里，英伟达围绕它建立了庞大的底层计算库、自动化编译链、性能分析器、多卡通信组件以及数百万开发者的使用习惯。PyTorch、TensorFlow 等所有主流深度学习框架，多年来始终默认将 CUDA 作为第一优先级。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7247890&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm7mpgZg7FJS1jLY6uDsLvDZmnOot5PYqwtKVT162FZykic6bEZuU0FsIFLITicQU6AOZdSBqts14W1K9IkksvtpJUaEFibCUX3ibOI%2F640%3Ffrom%3Dappmsg)

图注：早年 CUDA 技术栈示意图

由此形成了一种极其稳固的产业惯性：开发者选择英伟达，往往**不仅是因为芯片本身算力强劲**，**更是因为整个产业的存量代码都已经围绕英伟达硬件完成了适配**。即使对手造出了纸面性能具有竞争力的芯片，用户想要迁移过去，依然要面对巨大的工程摩擦力与重构风险。

AMD 并非没有意识到软件的劣势。**它长期维护开源的 ROCm 平台，提供了 HIP、HIPIFY 等代码转换工具，行业内也有 Triton 这类跨硬件 DSL 试图打破壁垒**。但现实工程中，自动化工具通常只能解决“语法能编译”，一旦遇到深度优化的复杂算子，生成的代码效率往往严重缩水，最终依然需要专家团队花费数月手动排查汇编。

**而 Mythos 的介入，彻底颠覆了这套研发的成本结构。**

当 AI Agent 具备了高阶代码理解与推理能力，它便不再是一个死板的转译脚本，而是一个**能与编译器深度交互的自主系统**。它能够自主阅读 AMD 的硬件白皮书，重构底层算子代码，随后调**用编译器在真实硬件上运行测试**；再**根据性能分析器返回的寄存器占用、访存瓶颈等数据，反复调整参数并自我修正**。

这意味着，过去严重依赖稀缺工程师工时的手工重构，正在被转换为由 AI 驱动的高并发、低成本自动化流水线。

更有深意的是，Anthropic 已经把这项技术突破转化为了极具分量的产业联盟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ffed44b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm7urcR8zGxJnq40mnbO6HGJ20iazrE8MDessDic7B7ISkbhPC9voA7ZTMLzsiaw87r6ytp9uxAEOgY2B2GG3heK5GkqcDW3UocUdM%2F640%3Ffrom%3Dappmsg)

今年 7 月 22 日，AMD 与 Anthropic 宣布达成深度战略合作：

• **超大规模算力部署**：Anthropic 计划部署最高达 **2GW** 的 AMD Instinct MI450 系列 GPU 集群，其中首期 1GW 预定于 2027 年上半年上线；

• **资本与股权绑定**：AMD 承诺向 Anthropic 进行最高达 **50 亿美元**的战略股权投资；

• **软硬件协同开发**：双方明确将利用 Claude 优化 AMD GPU 的真实运行负载，并直接利用大模型加速 AMD ROCm 软件栈的开发。

这让整个故事的商业纵深完全展开。

过去，AMD 需要靠有限的人力去艰难追赶英伟达积累二十年的软件帝国；现在，它直接联手顶尖大模型实验室，用最前沿的 AI 作为自己的“全职编译器架构师”。

对于 Anthropic 而言，这能帮助其快速接入高性价比的新算力；对于 AMD 而言，这是借助外部前沿模型强行补齐软件短板的捷径。双方实际上正在联手验证：**用 AI 的生产力，去打破软件垄断对硬件工业的限制。**

把所有芯片变成一个算力池

在路演中，Tom Brown 将这次技术突破置于一个更庞大的商业顶层设计之下：**彻底摆脱单点绑定，将异构硬件转化为统一的弹性算力底座。**

自 2021 年成立之初，Anthropic 就推行了一项在当时看来极不合群的技术路线：同时适配多种芯片架构。

在大部分初创公司选择完全依靠英伟达公有云实例以降低启动成本时，**Anthropic 投入了大量精力自建调度抽象层**。如今，Anthropic 宣布其模型已经能够在全球四大主流加速芯片家族上实现混合训练与推理服务：**英伟达 GPU、AMD GPU、Google TPU、亚马逊 Trainium。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b734868&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm5vKAsojnz9dn04nRo2iaycw7gwXIUtKflEbRJwuloUfGE3DCBIPa8icHasz0EFYcelJmJNPQZsqQ8U9NKALGV9vZRXuNly2SRBU%2F640%3Ffrom%3Dappmsg)

在具体执行中，Anthropic 并不强求所有芯片执行相同的工作，而是根据硬件特性分流：**有的芯片互联带宽高，专门承接大规模预训练；有的芯片显存大、每代币成本低，专门分配给特定推理场景**。

Tom Brown 将其定义为一个**跨供应商、跨微架构、跨地理区域的统一算力池**。

这套体系在商业上的**防御价值极高**。在算力供应链波动剧烈、单一巨头掌控绝对定价权的卖方市场中，如果系统深度绑定某一家芯片，就必须无条件接受其交货排期与高昂溢价。而一旦具备了跨架构迁移能力，Anthropic 就能在全球供应链中**自由切换**，根据**实际性价比和供应配额做最优采购**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54c902d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm49t3AgswQ8NCg8N2b55Ldbph5pcKNdL1gv6g6qDlmIUx4x4iaNRuaF2le2xTSt1icQf8jsNY2zXo3C0POtLLLvNKNriaClricDxBM%2F640%3Ffrom%3Dappmsg)

为了进一步压降成本，Anthropic 在路演中还披露了 **Anthropic Direct** 模式：公司开始跳过云服务商的整套高溢价打包方案，**直接租赁物理裸芯片，并部署在专为其定制构建的数据中心中**。这不仅大幅降低了综合拥有成本（TCO），**更成功把对数据中心基础设施的长周期投资，与对芯片硬件本身的短周期迭代完全拆解开来**。

所有这些工程动作，最终汇聚到了 Tom Brown 提出的核心概念：**“算力乘数”（Compute Multipliers）**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=430bc009&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm51HwI9OAcaE3ibfORQtjl1BftiaPfuuNOiaqibjAR94obia3iaTb2LNaaalIia1BQ5FnD7bnSUTE6EGoJrmcVdx05MVVJlYpTQgQiaJicM%2F640%3Ffrom%3Dappmsg)

在算力军备竞赛中，粗放地增加物理卡数必然会撞上资本开支、晶圆产能与电网负荷的物理天花板；而算力乘数，则来自于模型算法改良与系统底层效率的深度榨干。

如果**算法与编译优化带来一个 4 倍的算力乘数**，在商业上便意味着两种质变：

• 可以仅用 **25%** 的物理硬件投入，交付出与竞争对手同等智能等级的模型，换取极高的毛利安全垫；

• 在维持同等算力预算下，能够释放出相当于 **400 单位** 算力的极限模型能力，在模型前沿上保持领跑。

路演披露的数据印证了这一策略的成效：自 2025 年第一季度以来，Anthropic 以“业务收入除以算力及基础设施开支”衡量的综合经营效率，已经提升了超过 **4 倍**。

更具想象空间的是 Tom Brown 勾勒的终极演进路径：**递归式自我改进**。

当具备底层系统编程能力的 Claude 能够**持续、自主地去侦测硬件特性并挖掘新的算力乘数时**，大模型便开启了反哺底层物理基础设施的正向循环。3 天跑通 AMD 内核只是这场循环的一个切片，其终极形态，是 AI 正在成为自身算力工厂的优化设计师。

CUDA护城河何去何从

投资人 Marcelo P. Lima 宣称“CUDA 护城河已经消失”，显然带有二级市场的夸张修辞。

半导体系统分析师 Ben Pouladian 等一线技术专家给出的冷静反驳同样在理：CUDA 绝不仅仅是几段可以独立转译的算子代码，而是一套历经二十年打磨、涵盖软硬件协同、分布式网络通信容错与工业级稳定性的**庞大系统工程**。

然而，如果仅仅因为 CUDA 体系极其庞大，就断定 AI 无法撼动既有格局，同样会低估这次实验的深远影响。

**这场实验真正揭示的核心变量，从来不是 AI 能否在几天之内凭空克隆出另一个 CUDA，而是开发者“跨出 CUDA 生态所必须付出的工程转换成本”，正在出现数量级下滑的确定性趋势。**

在过去，英伟达最让竞争对手绝望的正是这种**转换成本（Switching Cost）**。即使外部竞争者给出了极具吸引力的硬件单价或显存配置，任何企业在决定切换架构时，都必须把几十名资深专家一整年的研发工时、业务迁移中断的巨大风险，通通折算进成本中。这道无形的工程摩擦力，构成了英伟达最宽厚的防护网。

但如果这些繁重的底层适配与调试工作，能够成倍甚至以指数级速度由 AI 自动化接管，企业替换芯片的经济账就会彻底重构。

这一变化带来的启示不仅属于 AMD，**对正在自研定制芯片的云巨头、以及正在艰难推进软件生态建设的国产 AI 芯片厂商，都具有深刻的战略借鉴意义**。

声明：本文为 AI 前线原创，不代表平台观点，也不构成投资建议，未经许可禁止转载。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9144971&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6G04plWa5tESlNeO9fDHgiarFtDdIJXvBlofwnHgTCMFTs4ySpydxWfmzPpcI60wkibNSpmS4oF8ia6nibwwviaUog6lNL9SjibJmqY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=10c4ed31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm5v1BApnicDiah8A943J0icSRMTqlrgaNV5hpNRL0crDcJrqb0PJ2MP2VmP7AYERaEr9oHLAtjRGQBMdic8s0zgsxvm8hchtxhNf1o%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)热度延续：12 月 AICon 北京站见

12 月 18–19 日，AICon 全球人工智能开发与应用大会将在北京举办。本届大会以探索 A 应用边界为主题，设置 13 大技术专题，覆盖大模型后训练、推理优化、Agent 工程、知识工程、智能体评测与安全、自进化系统、AI 软件交付、原生架构及组织变革等核心方向，汇聚一线技术专家，深入分享 AI 技术突破与企业规模化落地的真实实践。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cb180865&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNjrd9Gmj1qdyZGia686UZ5jT1Sl1M1KRcV2okvFlbefJ4BpAeqia2SIYATnNnvJS5Z0t78RoQeXC0969d7j0VDVLicXibHUhvOoAxY%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D32)

##### 今日荐文

[刚刚！Anthropic杀入具身世界：Fable5.2真机对弈62步跑通纠偏，挖角特斯拉Optimus具身骨干](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669316&idx=1&sn=e17f408fb48fc71e0c1b9c37e282c4fa&scene=21#wechat_redirect)

[Jeff Dean、李飞飞齐给 RSI 泼冷水：硅谷热炒 AI 自我进化，究竟有多少是幻想？](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669298&idx=1&sn=540e6f3284d7f73a483d2020ff5f2be5&scene=21#wechat_redirect)

[AI短剧《持械入宋》播放超120亿登顶红果！特斯拉Optimus机器人成本3万美元，考虑只租不卖；DeepSeek Harness日活破154万｜AI 周报](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669290&idx=1&sn=01a7fefe618216059fb6f908cd092139&scene=21#wechat_redirect)

[谷歌启动全球自愿离职计划，最高补偿12个月工资！哈萨比斯：未来一个人或能干十个人的活](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669280&idx=1&sn=a6b5b6d4dd8429ea4fcb59be61c1403f&scene=21#wechat_redirect)

[Anthropic团队零Rust经验起步，靠Claude完成核心API跨语言重构：CPU省40%，延迟降20%](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296157&idx=1&sn=c39c325949b7d1374796112db7d6caa2&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d95b2fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZBjVrHIdkOnuwJnWZEgj3C0zJnf1iaYSvWWIkchT1kR9m13cSrszq2icExufMBR3wanOGRM3glOY8Z5RribVVsMUA%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

你也「在看」吗？👇

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9639afea&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1NDA4NjU2MA%3D%3D%26mid%3D2247669362%26idx%3D1%26sn%3De726dc471a1f3571e6699da8f0d0a717)

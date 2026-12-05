---
title: "openJiuwen CoRSI首发基于“内外卷”的卷积RSI自我改进技术ConvRSI"
source: "CSDN"
category: "技术工程"
score: 80
published: "2026-12-05T11:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839535&idx=1&sn=0f73cfa822ccb09fcb7d1a5d98f3aed7"
tags: ["ConvRSI", "多智能体", "递归自我改进"]
---

# openJiuwen CoRSI首发基于“内外卷”的卷积RSI自我改进技术ConvRSI

openJiuwen提出ConvRSI，在潜空间用智能体内卷积与图卷积完成多智能体递归改进，MATH-500达75.0%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839535&idx=1&sn=0f73cfa822ccb09fcb7d1a5d98f3aed7)

## 内容

CSDN 2026-12-05 11:00 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7bdfbb53&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjExKLojRSYLzUKlBocYpBB1lNiajqzj083nOiad8Rzdmsqbibjll2wiahs3rxLtPyddcbdkibhYPIyrMiaR6eN33OgeUMOUPF8yvriaDMQ%2F0%3Fwx_fmt%3Djpeg)

探索如何让多智能体在多轮协作中以更低的计算开销改进任务表现。

多智能体递归自我改进（RSI）依靠多轮反馈来修正规划、推理和答案。轮数一多，后续步骤往往要等上一轮执行完才能开始。如果智能体通过文本反复交换中间结果，还要多次解码和重新编码。计算开销和等待时间随之增加，早期的错误也可能传到后续轮次。

JiuwenAgentOS通过openJiuwen CoRSI获得持续演进能力。此次，openJiuwen CoRSI首发基于“内外卷”的卷积RSI自我改进技术ConvRSI，探索如何让多智能体在多轮协作中以更低的计算开销改进任务表现。

ConvRSI先做“内卷”，用智能体内部卷积融合任务、角色等特征，再做“外卷”，用图卷积沿协作拓扑聚合各智能体的消息。两步都在潜在空间完成，同一轮内可以并行更新，各轮所需的软前缀也可以在协作开始前预计算，减少中间步骤反复编解码的开销。

* <https://arxiv.org/html/2611.20891>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b48eb4f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEx8W1ePJy5bjGYc43plpPbPP5ZKwaBn3TCTiaoNUq6sF4VEzcHqAFV8x0SQnznu8iblibYAFNksqQa1zTD0UYGfcscYRsZpHDWtOU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在Sequential Light模式下运行三轮，ConvRSI在MATH-500上达到75.0%的准确率，在MBPP+上达到32.9%的pass@1，两项测试的总耗时均短于同轮数的两种递归基线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

核心思路

在多智能体推理中，规划、评审和求解智能体可能需要多轮交换信息。ConvRSI在协作开始前，用图卷积逐轮更新消息，为各模型准备每一轮的软前缀。每轮先由各智能体生成局部消息，再沿通信图聚合。更新后的消息同时用于构造本轮前缀和下一轮的消息特征。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a66d03c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEzSRShJgdywB1Q9Tjd55ID8ATPvsG7IrXnhE2PFCx4NIPdDW5YeXH5UpFLN1kSibc7iaJC1yic856JuSiax5EQ9zv2WtLqico0ZzchQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图1 ConvRSI在同一槽位上的消息更新。上方蓝框生成各智能体的局部消息，下方绿框用图卷积聚合，左侧虚线将更新后的图消息传回下一轮

图1右侧列出了五类特征。各智能体先用冻结的语言模型编码任务、角色、系统提示和可选的经验文本，再将每类文本汇聚成固定数量的向量槽位，供后续各轮复用。第五类是消息特征，第一轮用掩码置零，后续轮次由上一轮的图消息映射得到。

“内卷”（智能体内部卷积）对应图1的蓝框。各智能体在每个槽位上沿特征类型轴做一维逐通道卷积。卷积核在任务、角色等特征类型之间滑动，各槽位独立计算。智能体对卷积结果加权汇聚，为每个槽位生成一条局部消息。

“外卷”（智能体间图卷积，GCN）对应图1的绿框。它将各智能体在同一槽位的局部消息堆叠起来，按通信图同步聚合。每个智能体也通过自环聚合自身消息。图中的Mᵗ和Mᵗ⁺¹分别表示图卷积的输入和输出。更新后的图消息既生成本轮软前缀，也沿左侧虚线进入下一轮。

为什么软前缀可以提前计算

软前缀是一组放在对话输入前的连续向量。图2左下的卷积递推只依赖已缓存的静态特征和上一轮的图卷积输出，因此可以在协作模型运行前，按顺序算好每一轮的软前缀。

相邻两轮有先后依赖。每轮内，各智能体可并行生成局部消息，不同样本和槽位的图卷积也可以合并成批量运算。协作开始后，各模型按调度读取本轮前缀。智能体之间还通过InnerLink和OuterLink将输出隐状态转换为接收方可用的连续输入。

从各自训练到联合训练

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e242f628&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyBvibWhEejwApOtglzSBGJGE1wvFq5E9Vib6tiaUyOJwvYnKH6a3iczFVqSVqibzvAPwAD7GMp5LAQXPzibdI00ib2YIkmy6BYsRTxLw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

 图2 ConvRSI的两阶段训练。上半部分是各智能体独立进行的内层训练，左下预计算各轮前缀，右下按调度执行协作并计算最终输出的损失。火焰标记可训练组件，雪花标记冻结的语言模型。

内层训练，看图2的上半部分。各智能体根据自己的局部消息构造软前缀。冻结的语言模型读取前缀，用参考输出的前文预测下一个词元。各智能体独立计算局部交叉熵。

外层训练，看图2的下半部分。左下逐轮预计算前缀，右下的各模型按调度读取前缀并交换潜状态。系统在最终输出处计算交叉熵，联合更新槽位读取器、局部卷积算子、前缀映射、图卷积和OuterLink。语言模型与InnerLink保持冻结。

推理，系统用相同的图消息递推生成各轮前缀。中间步骤沿用连续隐状态，最终的输出模型逐词元生成答案。

文章进一步分析了递推的稳定性和开销。图消息更新和协作状态传递满足论文中的收缩条件时，两类状态的扰动会随轮次衰减。在每轮开销固定时，卷积总开销随轮数线性增长。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

实验配置

为了评估ConvRSI框架在不同领域上的效果，研究团队选择了数学解题(MATH-500)，代码编写(MBPP+)两个类型的数据集。使用的多智能体系统则选择了Sequential Light和Mixture两种模式，包含以下角色与模型：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16faa02d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEyw59zVwsqmwI1iaiaHWBEH17x9DBl1V6sWiavRa9uqaluaf3zSn5feRibFHtI6jncGMXb8dLHOgMYm2f7TmAfVwfZeIXjAicTfZNicA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表1 各智能体系统包含角色与相关模型调用

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

实验结果

得分和耗时如何随轮数变化

我们在MATH-500和MBPP+数据集上评估了ConvRSI，其中递归轮数r取值1,2,3。表2展示了两个baseline与ConvRSI基于Sequential Light模式在MATH-500上的准确率，MBPP+上的pass@1，在NVIDIA RTX 4090D GPU上的总数据集运行耗时，以及平均每题生成的Token数量。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=07dbce0b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExupGncu58x0nYg1mgxkImQ2FcARWFsUWGrWzsCRnElqUIZbjBYCRicfBrKRl9WIpvMYO5KZbibSyPfzmg73szX3nLbQZJGdEXtw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表2 在MATH-500和MBPP+数据集上，不同递归深度下的性能与推理效率

在MATH-500数据集上，ConvRSI准确率在r=3时达到75.0%，比同轮得分较高的基线RecursiveMAS高3.6个百分点。而对于MBPP+数据集，在r=3时，其pass@1达到32.9%，分别比RecursiveMAS和Recursive-TextMAS高出0.8和3.8个百分点。效率方面，在各个递归深度下，ConvRSI完成两项基准测试所用的时间均更短，生成的Token数量也更少。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=33491727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzkHXYRmtJfNCactQoRg8mQMIOtbUxGAynsO8zCxGSOiasqNQhjdy25MI9zjukibnYfblHx4S1oRc52hYKOFNOQ4VCyB2a2iaoc8I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图3 评测得分与推理总耗时示意图。横轴为基准总耗时，纵轴为得分。沿每条线从左到右依次为1、2、3轮，实心为第3轮。

数学推理。ConvRSI从一轮的71.6%提升到两轮的72.4%，三轮比同轮的RecursiveMAS高3.6个百分点。三轮ConvRSI跑完MATH-500用时1,459秒，比一轮RecursiveMAS多50秒，准确率高4.9个百分点。

代码生成。一轮时，Recursive-TextMAS以30.4%领先ConvRSI 0.4个百分点。ConvRSI在第二轮反超两个递归基线，三轮比RecursiveMAS高0.8个百分点。三轮ConvRSI跑完MBPP+用时695秒，也短于两条基线各跑一轮的时间。

不同多智能体模式比较

表3显示，在两种协作模式下，ConvRSI的表现均优于RecursiveMAS。在Sequential Light模式中，它在MATH-500数据集上提升了3.6个百分点，在MBPP+数据集上提升了0.8个百分点。在Mixture模式下，提升幅度更为显著：MATH-500的准确率从60.6%提高到65.8%（提高5.2个百分点），MBPP+的pass@1指标从47.4%提高到50.3%（提高2.9个百分点）。因此，在Sequential Light模式中所观察到的性能提升，在通过汇总器(summarizer)整合各专家模型输出的模式下依然成立。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7825633f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEys23IdpakdmtL2emYXvOWfqjkVqxWEDak4tTEatCKS4OR0oAxx7ZVibFpz2p3EwfwzhTqy9hn1RK64hkFDLIr7atoSxmdAPoGk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表3 与RecursiveMAS在不同多智能体模式下性能对比

与其他自演进方法的比较

ModularRSI优化智能体模块，Hermes+复用记忆和技能，MASS搜索多智能体工作流并用生成的轨迹做自训练。按表4的模型配置，三轮ConvRSI在两项任务上均得分最高。在上述三种基线方法中，MASS的Level-1配置在数学任务上得分最高（68.7%），采用Qwen3.5-4B的ModularRSI在代码任务上得分最高（32.1%）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da3dd661&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEy24eE4f1aX17718pORwTVHgc22zKrbVrdEOHTqOWPEeBu7FaCjojkSCrDNIz1iaUyBr84cic8QYMHuB4Mv6gaDYRCiaIGJVv5dgQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

表4 与其它基线性能对比

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

## 总结

openJiuwen CoRSI首发的ConvRSI将“内卷”（智能体内部卷积）与“外卷”（智能体间图卷积）结合，用于多智能体递归自我改进。通过在协作图中联合优化智能体特征并聚合信息，ConvRSI实现了潜在空间内的个体优化与群体演化。其基于矩阵的运算方式不仅支持并行计算，还能适配多种不同的多智能体协作模式。实验表明，在各类多智能体协作模式下，ConvRSI均能在提升任务性能的同时，降低计算成本与延迟。未来的研究将探索更多样式的智能体协作模式，并将ConvRSI扩展至大规模智能体集群。

关于openJiuwen CoRSI：为JiuwenAgentOS提供持续演进能力的递归自我改进系统，以AI研发下一代AI为目标，以Artifact、Harness与模型的协同演进为核心。组件可独立使用、可组合部署，让企业AI系统运行更快、成本更低、任务更准、经验更足。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=20f316d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzFoNoIiczTsq7PrFp29Yat6a2S4cUibyibvwZwDUbppDDhPOYzia0FEHSXEiby5zmNxRAoagWjwwQFnjA4QXh6c02Up33fMtjRUS7k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

相关链接：

* openJiuwen官网：<https://openjiuwen.com>
* WorkSwarm官网与下载：<https://openjiuwen.com/workswarm>
* openJiuwen GitHub开源代码仓：<https://github.com/openJiuwen-ai>
* openJiuwen AtomGit开源代码仓：<https://atomgit.com/openJiuwen>

CoRSI开源代码仓：

* AtomGit：<https://atomgit.com/openJiuwen/co-rsi>
* GitHub：<https://github.com/openJiuwen-ai/co-rsi>

* Arxiv：<https://arxiv.org/html/2611.20891>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b6433e3a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839535%26idx%3D1%26sn%3D0f73cfa822ccb09fcb7d1a5d98f3aed7)

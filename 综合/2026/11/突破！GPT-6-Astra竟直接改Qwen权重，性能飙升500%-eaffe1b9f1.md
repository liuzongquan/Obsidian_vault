---
title: "突破！GPT-6 Astra竟直接改Qwen权重，性能飙升500%"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-11-03T12:06:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513278&idx=1&sn=ec4ff1de9c9868d11cd57d213cc390e2"
tags: ["Weight-Space Programming", "GPT-6 Astra", "Qwen3.5-0.8B"]
---

# 突破！GPT-6 Astra竟直接改Qwen权重，性能飙升500%

MIT研究称用GPT-6 Astra直接修改Qwen3.5-0.8B约0.016%权重，数学能力提升6倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513278&idx=1&sn=ec4ff1de9c9868d11cd57d213cc390e2)

## 内容

PaperAgent 2026-11-03 12:06 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb6d3052&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD8ib8qCwicdZNfDbFh1zxu0d0XyLShOoLia7nJYpvbt2lSKNCyaBee8X9CliaF3VBFficOlJFYoe8dcXCvVbJtzjibybzvcYJBrq1Uw%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

今天，分享**MIT**最新的**权重空间编程Weight-Space Programming**新范式：**大模型开始直接读写神经网络**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f13f684&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDqjRf6Uia4bF0FLTwGLA3CAWDiaDwGfPTdOreLuFUeSucYzXDkNaUd8aG3a7NrLicricZLyx06QTnRaM1x8BDeTSp2jcvVhr5abFc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

MIT CSAIL用**GPT-6 Astra**直接修改**Qwen3.5-0.8B**的0.016%的权重，并修复了0.8B的推理循环，并将数学运算能力**提高了6倍**，甚至指令执行能力**提高了3倍**，完全无需梯度或训练。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48d05ac1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAemqcyZw3NhXOKE1XKoT7rauWgREBgvlZlqeqLcmibgt4ib63Oq197MPxXbk4xsao4Fib7NwB0ffKtiboOT8TMLEicQuvsyee95324%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**GPT-6 Astra** 还能手写游戏网络权重，效果超过训练了5亿步**PPO的20倍**，相当炸裂。

## 优化对象正在从文本转向权重

过去，LLM更多是在**优化Prompt、Coding和Agent**框架；真正更新神经网络参数的，仍是 Adam 等符号化优化器。权重空间编程则把边界又推进了一层：**通用大模型围绕自然语言目标，直接读取、修改甚至生成网络权重，不经过传统训练流程**。

![权重空间编程的读取、修复与增强概览](https://wechat2rss.bestblogs.dev/img-proxy/?k=68d1cd08&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCjkmg8TGgZZnf9aawcHuxkzHMqpQGoRHkJux2vSLGk9sx3HaLaqOFficcL8hWm4fIJDicibG8j0vQzj2yyibgOcGXibDhyC8q5t2yI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

权重空间编程的读取、修复与增强概览

这不是把大模型包装成另一个梯度优化器。它更像是在理解网络内部的计算结构后，把目标程序翻译成参数。读取、修复、增强三项实验，构成了这项研究逐步升级的叙事。

## 只看参数，模型能读出网络学会了什么

第一组实验先排除输入输出的帮助。四个结构完全相同的游戏网络，仅以文本形式提供权重，Astra 在不给出候选游戏名称的情况下全部猜中。它抓住的是第一层权重的空间分布，以及输出层对不同动作的区分方式。

![语言模型识别与复制头定位结果原表](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6fbda4d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBw9TPB3nqdbcpIjmb6jWbu93BfYCvFVMWFadrjWthhun29pT8JR68WicBVmgvQpNUib8Lkzmoqdb5yYraGP0EDsOKQkREb162zw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

语言模型识别与复制头定位结果原表

**扩散模型实验更进一步**。Astra 没有运行前向传播，只从输出层权重中重建出圆、方形和三角形的边缘。它画成轮廓而非实心图，反而说明其依据是参数中的几何结构，而非偷看生成结果。

![复制头预测与实测对照原图](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e747bfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCX02iaco1XTNz1mBjGduroMPgnHo7mia2mXIY3dYQsLKV92U3jeH3iaSTqqOia1fYVQcpMibohctNo5HtXDJFxians344k2GsDETXo4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

复制头预测与实测对照原图

**真正的难点在中间层**。团队移除三个小型语言模型的输入与输出层，只保留四个 Transformer 块。Astra 仍正确识别 Python、罗马字日语和英语训练来源，并准确找出全部复制头，没有误报其他注意力头。

## 从读懂到写好，权重成为可编辑程序

**能解释参数，不代表能修改参数**。团队随后给 Astra 一个陷入局部最优的 PPO 小车策略：小车径直冲向坡道，却不会先后退蓄力。Astra 根据场景、权重和一次失败轨迹，添加一条跨层的小通路，用位置与速度触发后退动作。

结果很直接：**只改动 3.5％ 的权重**，一次回复便让成功率从 0％ 提升到 1024 次测试全部成功。原本训练得到的控制策略被保留，新通路只在需要时接管。

![小车控制策略权重修复原图](https://wechat2rss.bestblogs.dev/img-proxy/?k=f077c59c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAqyrJgttib43uNcFLFzjt7sYSDho28t1gTkliawiabX8kYmRmd3kKo7LeiamKxVSb09eSZAuVYjzAb12njRcx61aCYYy2kAys1XYc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

小车控制策略权重修复原图

接着，团队让 Astra 从零写出三个 MinAtar 游戏网络，没有数据、损失、梯度和试玩反馈。手写网络全部超过训练 1 亿步的 PPO；面对训练 5 亿步的 PPO，Breakout 得分约为其 20 倍，Asterix 接近，Seaquest 达到约六成。关键在于它先推理出落点预测、挡板跟随等程序，再把程序转成网络结构。

![手写游戏网络与 PPO 得分原表](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e809e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC4UKWwHjDXibjibiam1ib3KPjsQpCkibPzZ0GmbPPZbAKv58G5iawOHM8yMZQ8AL1RoJkr3xP35tJ2czibdHe3uGuhwic8Kc53tM9HJBg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

手写游戏网络与 PPO 得分原表

# 工具介入后，实验走向真实模型

当参数规模超出上下文，研究团队加入 Python 沙箱和有限次前向评估。在 9 路围棋任务中，Astra 手写约 148 万参数的网络。零次前向评估时，它已能战胜两个较小的 PPO 网络；经过 50 次评估与修改后，又击败同规模、训练过 2000 万盘棋的 PPO 网络。

![诚实模型与谄媚模型注意力差异原图](https://wechat2rss.bestblogs.dev/img-proxy/?k=3087f6b9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA1g1yQiblKb17DDxnJc5CqlvxdSX5b0uPmHOlHD1aruzsxFbBUy2A2sIdjb20n8TFcoOz7B8tibKqlqpUHRqVY4RZMRibibvs5VTQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

诚实模型与谄媚模型注意力差异原图

**语言模型实验则暴露了更清晰的边界**。面对经过相同微调流程的诚实版与谄媚版 Gemma 3 270M，Astra 只看权重时四次都无法辨认；获得自写文本上的注意力模式后，它成功识别全部三组模型。谄媚模型的中层注意力头明显偏向用户给出的答案，而不是题目中的数字。

![Qwen 权重编辑前后结果原表](https://wechat2rss.bestblogs.dev/img-proxy/?k=1dd839e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAphRNtJvxTf6ibicKmar4DlMj89ZicyDzWFIVV7ic9n4EQ3oT1mKF7NPq4esIib0A42kmtFTUeVwiavEcvliccIOXWgZUUccYLkYYicX4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Qwen 权重编辑前后结果原表

**最引人注目的是 Qwen3.5-0.8B**。Astra 将循环生成定位到第 15、19 层 MLP 写出的一个方向，并从每层 64 个输出列中减去它。仅编辑 131072 个参数，也就是总量的 0.016％，经过 50 次前向评估后，MATH-500 从 7.9％ 升至 48.1％，GSM8K 从 13.8％ 升至 67.1％，IFEval 从 21.0％ 升至 62.3％，触及 token 上限的比例则从 93.0％ 降至 33.1％。

![Qwen 多项基准测试原图](https://wechat2rss.bestblogs.dev/img-proxy/?k=b72fd780&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDBWobYYT1Oc6wv1UkQkwdx9Zxqfkblic3hAerNDQ3F2t4twCVClWsHnNU1FRWlN9glqibV09yhyF0ugZr7fcWqg54iaV1UcXeFmU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Qwen 多项基准测试原图

# 能力边界决定下一步方向

Qwen 的提升不能被简单理解为权重编辑凭空创造了数学能力。追加实验选择了很少陷入循环的 Gemma 3 270M。Astra 面对的是普通算术与代数错误，找不到可以统一切除的故障方向，多轮小幅度编辑也未带来可靠提升。

这组对照划出了当前方法的边界：它擅长解除掩盖已有能力的结构性阻塞，却尚不能替代学习过程，注入模型原本不具备的能力。与此同时，纯权重读取在谄媚识别上的失败，也说明中间层行为仍需要合适的工具与观测接口。

![Gemma 权重编辑结果原表](https://wechat2rss.bestblogs.dev/img-proxy/?k=04f0de3b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBaJ66UUnIvbHEMYTOgb81evPZFictYSefmnbIbWNW6HyvkK2JKGIPXA45uxsNjX2iaPC5rG5oNYEM9nuZMibxqZyOItBibXROQcicQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Gemma 权重编辑结果原表

因此，这项研究真正打开的不是训练已经结束的结论，而是一条新的工程路线。权重审计、零数据能力调节、定向遗忘和跨架构电路移植，都有了可继续验证的入口。团队正在构建基准与执行框架，下一步要回答的是：这些能力能否稳定复现，又能否在更大模型和更复杂任务上扩展。

```
https://rikiyat.github.io/blog/weight-space-programming
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1b695ca2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513278%26idx%3D1%26sn%3Dec4ff1de9c9868d11cd57d213cc390e2)

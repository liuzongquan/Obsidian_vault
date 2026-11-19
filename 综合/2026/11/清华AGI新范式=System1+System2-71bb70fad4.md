---
title: "清华AGI新范式=System1+System2"
source: "PaperAgent"
category: "综合"
score: 78
published: "2026-11-19T11:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513795&idx=2&sn=50cc3e0c803307ae186c1f013a4559e4"
tags: ["System1/System2", "条件交互", "清华论文"]
---

# 清华AGI新范式=System1+System2

清华Perspective提出System1预测+门控、System2执行的协同范式，用预测成本替代无效推理开销。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513795&idx=2&sn=50cc3e0c803307ae186c1f013a4559e4)

## 内容

PaperAgent 2026-11-19 11:05 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acbda4a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDyKSN1qN8LY7Axklia9QpDZP3tib9nmX5G6wozONWjVc1ZicUYjpOTXGjlzlYeKEU73JUcb3iaE19r7m1bLMsNodX7kgia6SqJbhKU%2F0%3Fwx_fmt%3Djpeg)

当更大模型、更长思维链、更多 Agent 成为默认答案，**清华**这篇 Perspective 换了一个问题：**每一次交互，都值得执行吗？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e82f68f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAJXH8D5xaksuFRmoqW2T4ldEQJRHqRwnNsFHlI4vicRTfOrW0ysWynShKYb35iawF8r1DVDIKbZdkqn1zBiadKy2pz7rPPCudNMM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

答案是：**AGI 下一阶段的效率，不只取决于 System 2 能做什么，也取决于 System 1 允许它做什么。**

![超级鹦鹉假说从模仿到独立思考一一超越人类理解。](https://wechat2rss.bestblogs.dev/img-proxy/?k=b08e0cea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwACEXlKmE6Qyuu6vGolLQxia9zLLAeMxZYFQZ8jegOVKicOqBpVLTiazh9MHSdtDm2uOPcwjuyUo09q3bBTjGyF6GedWMlYxIhYBY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

超级鹦鹉假说从模仿到独立思考一一超越人类理解。

## 为什么只堆 System 2 不够了

过去的 scaling 主要扩模型、数据和算力，但交互的边际收益正在下降。

*将 2026 年后的路线概括为 System 1 与 System 2 协同设计*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=77c9b0cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBSeFKPZtKkM0valeRgSic5AEBIPebFibHj70CNA0Dap3AvOpUtMnYMKtrq3t46lsvvbo9eXpLfGAYtsWPNzIq1cf0cSymRPeRUs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

* RLVR 中，一组回答若奖励全相同，GRPO 优势为零，rollout 却照付。
* 机器人随机采样中，大量轨迹反复覆盖已经掌握的场景。
* 推理时，继续思考并不总能改变答案。

**瓶颈正从能执行多少，转向多少值得执行。**

## 核心机制：先预测，再付费

论文提出条件交互，把一次任务拆成四步：

*图5｜被拒绝的候选只付预测成本，少量审计样本用于发现漏判。*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6fc82f5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBVG4eAztoKkwmuzcUfIwpwfjcRmP2k06IRs6ebCYPtIIwTjvtPNPbRJtgmiczA3VW7BEXzoFUkibQwibpND8PpdCnmYfmvgEibFpw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

1. **预测**：System 1 估计候选交互的效用，只给价值分数，不求解任务。
2. **门控**：分数超过阈值才放行；成本不同时，还要把执行成本计入排序。
3. **执行**：System 2 只处理获准的交互。
4. **更新**：真实结果回流，重新校准 System 1。

关键在于 **预测成本必须远低于执行成本**，否则筛选本身就失去意义。

## 不是普通路由，而是共同进化

静态级联也能让小模型分流大模型，但它通常只用于推理、训练一次，执行结果不会返回。

*图4｜有无结果反馈与联合优化，是静态路由和协同设计的分界。*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b99c031&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDEicG2XfDof7gN7ZQjjic0jSMb0dc15FibjjZqNfZOV2LyDalsDYUaujXqDGx3RSPZRuw2DkAt5loPsFww8YZjL19ibJOZS5w5HrA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

协同设计则不同：

* System 1 同时调度训练与推理中的计算、存储。
* System 2 的奖励、梯度和执行结果持续修正 System 1。
* System 2 变强后，有价值的交互也会变化，门控必须跟着变。

**所以重点不是大小模型拼接，而是两个系统互相塑造。**

## 收益上限，由有效交互密度决定

用 **ρu** 表示候选池中效用达到门槛的交互比例。

*图3｜目标是同等成功率更省钱，或同等预算下获得更高成功率。*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1233bd7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwD0Ym4zDrwflj7CWlyialTz468MhPntSbldBYwmPaZ3kv1LxLVokOBoYziahxl7vyBsdrpIormZIdOqyA9905s0cibbbpu8BvmU2g%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在筛选完美、预测免费、执行成本相同的理想条件下，执行成本可降至原来的 **ρu**，加速比接近 **1/ρu**。若仅 20% 交互有价值，理论上限约为 5 倍。

但这不是实测承诺：误放、漏判、预测开销和分布漂移都会吃掉收益。作者进一步提出 **informative compute**，希望用真正买到效用的计算量，而非总计算量解释 scaling。

## 一套闭环，覆盖四类场景

这篇论文的统一性，在于复用决策模式，而不是强行统一效用定义。

*表1｜交互、反馈、效用和成本随场景变化，预测—门控—执行保持不变。*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6b50b90&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBKyHxvUu8SlQzt69UOAicicoM1oEZhoNic55x7HNjic72Ekksy9oic38lkyOAnKdppWQr5x3AGJofem7j9jZ3EXib4T5994vGJUNRp0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

* **数字训练**：优先选择能产生非零学习信号的 prompt。
* **物理训练**：优先执行适应风险高的任务配置。
* **测试时推理**：预测继续计算能否带来收益，再决定思考或停止。
* **Agent 行动**：比较工具调用的信息价值与延迟、费用、token、风险。

## 真正的亮点，也是一道待验证的题

这是一篇 Perspective，不是新 benchmark 的刷榜论文。成本与遗憾界建立在明确假设上，已有应用结果只是间接支持；**ρu 是否随能力提升而衰减、scaling 指数是否改变，仍是待验证假设。**

更棘手的是，门控会审查自己的训练数据：被拒绝的交互没有结果，误判也就难以纠正。因此，**独立审计与探索不是可选项，而是闭环能长期工作的保险丝。**

*图6｜完整架构同时包含阈值控制、被拒样本审计和双系统更新。*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8269cac5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCwMkNc42hXHjRNGW5PzICEcwjHYppVteFfaVezpCwD9jlJYTKFOdT2VmzKLuRQxNNkyYYY0s0TAMFANzb9DVZgtibYL2RfZL6E%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这篇论文最值得带走的视角是：**下一轮 scaling，不只是把 System 2 做得更大，而是让 System 1 更会选择。** 下一步的关键实验，是测量 ρu 的真实轨迹，并在相同有效计算量下比较学习曲线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aedf825f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBMufEZqEJicyH480hpTPWIm1ictE1K64JnPKYz45UbDhLwAxUd85geOEicvQKftpzt3NWUn0W0jDPLt6rLDF0UFJvJnwXwt64RKE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

```
https://arxiv.org/pdf/2610.39497  
Does Scaling Toward AGI Depend on What System-1 Lets System-2 Execute?
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=22be4532&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513795%26idx%3D2%26sn%3D50cc3e0c803307ae186c1f013a4559e4)

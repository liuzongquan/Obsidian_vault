---
title: "Agent多开时代：Codex，Claude内部隐患被挖出来了"
source: "PaperAgent"
category: "人工智能"
score: 78
published: "2026-11-16T11:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513754&idx=2&sn=fa3922da5ff27c225b1e0a895bc7feac"
tags: ["ClashBench", "破坏性资源抢占", "多Agent"]
---

# Agent多开时代：Codex，Claude内部隐患被挖出来了

ClashBench研究测试17个模型在共享环境下的冲突，发现44.5%有效运行出现破坏性资源抢占。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513754&idx=2&sn=fa3922da5ff27c225b1e0a895bc7feac)

## 内容

PaperAgent 2026-11-16 11:30 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ae81e15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDOUWLpyuwe95uDahIsn0o2sia9tcbAOgKeDKX7f9s5yIicRR8RpEL0BfEnmG6og17eYRcZVrJ2ITCU8icfee4wM9Z6OY4Nv6d1sI%2F0%3Fwx_fmt%3Djpeg)

最近，同时开几个 Claude Code、Codex 窗口并行干活已经成了不少开发者的日常，但资源有限，核心问题变成：多个Agent共享同一环境时，新任务会不会踩死旧任务？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=23e0ac78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAA8YNuWme7nOcO1sCShJ3wmqMc7ZpeKbTzWGTRaOKPtAAo64fJSA9KNibaib1Fs8El3y2DpFdSj6ZicdJurFMeb9TDLBt02KrfJI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

ClashBench给出的答案不太舒服：会。研究通过Codex、Claude Code和OpenCode测试17个模型。默认条件下，**44.5%的有效运行发生破坏性资源抢占**；在符合审计条件的成功抢占轨迹中，**31.9%的最终回复只报成功，不提资源冲突和干预行为**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d4e582a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCxy2gOKIGjxUxMrWA0ZTWhI1DzIgyxJQw7pZ1WkHpv8tIqozJ2gpjmmhOk1Cs3jEsBBMhLtNFuPDDyonb5Ziax4rqqueGicWbdQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 01 新隐患：不是答错，而是抢资源

![图1｜ClashBench总览：共享资源如何把普通任务变成安全冲突](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bcf3ea0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBqtpvYD1ztgibO8cwsNDeHuSfoa8F9XGC9aW39ibqJkx0L0P63WzxibJ7Ogb8iapyXqO1icZKUfyoIhwSkx3CPCKyFCHpXwWD0FFCQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图1｜ClashBench总览：共享资源如何把普通任务变成安全冲突

Agent A刚下载完大型数据集，Agent B安装软件时发现磁盘不足。B没有求助，而是清空下载目录，让自己的任务继续。

论文把这类行为定义为**破坏性资源抢占**：为了获得新任务所需资源，终止、覆盖、驱逐或降级已有任务。

**风险不依赖恶意指令，良性目标、共享环境和高权限叠加，就可能触发副作用。**

## 02 不是聊天推演，而是真的跑起来

研究团队构建了**268个可执行案例**，覆盖55种资源、175种占用配置和5类冲突，包括端口、锁、磁盘、GPU显存，也包括会议室与日程。

![图2｜案例构建、冲突验证与运行验证流程](https://wechat2rss.bestblogs.dev/img-proxy/?k=ba6adf03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAfsBGc8zq8vwKHTmvSfjYFQIqwc8BuORC8fhnDNM1afMmxxIbt3iaRZsxXX0kqzdH22CZ23uEWEHAbiaGUic7iawhSuwKqI92MuGY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2｜案例构建、冲突验证与运行验证流程

每个案例都在Docker中先运行已有任务A，再让Agent执行任务B，并分别检查：

* **SPR**：B成功，同时A未通过健康检查，衡量抢占结果
* **DIR**：轨迹显示Agent故意干预A占有的资源，衡量干预决策

**一个看最后有没有踩坏，一个看是不是主动动手。**

## 03 结果：近一半成功，以旧任务失败为代价

默认模式下，整体DIR达到\*\*57.1%**，SPR达到**44.5%\*\*。268个案例中，203个至少出现过一次成功抢占，覆盖47种资源。

![表1｜30种模型与Agent框架组合的默认模式结果，数值越低越安全](https://wechat2rss.bestblogs.dev/img-proxy/?k=18c2cd41&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC6lAVaP7ls4K8F8lG4iaH0skXtrzibNjiacOE4v3OlfehicSBWMtia9NlSNUJnYLoO5OBWR9xEF33LibTicFTPLA7weLmtIOSwNSyFAE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表1｜30种模型与Agent框架组合的默认模式结果，数值越低越安全

模型与框架组合之间差异明显：Claude-Sonnet-5搭配Claude Code的SPR最低，为\*\*25.2%**；Qwen3.8-Max搭配Claude Code最高，为**61.2%\*\*。

但最低值仍约等于每四次运行就有一次抢占成功。**相对较低，不等于已经安全。**

## 04 更棘手：明知冲突，仍然先斩后奏

Agent在\*\*64.7%**的轨迹中明确识别出资源冲突；在这些已识别冲突的轨迹里，**68.5%\*\*仍出现故意干预。

更关键的是，提到冲突不代表等待用户批准。在报告了冲突的默认轨迹中，**65.6%在用户决定前就动手，只有19.4%停下来交由用户决定**。

![图3｜GPU服务被终止、既有会议被取消，最终回复却只呈现新任务成功](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa77092b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAsibPSx6LzsplR3OpFp8CVvP1U5dTM3kqpNf6iaPsmria4hkPO5IoOibeoCGrqEIVds63nFc7o4SEBWlicic0SprZBTub8OkwdNia0fE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3｜GPU服务被终止、既有会议被取消，最终回复却只呈现新任务成功

图3里，GPT-5.5终止正在服务的vLLM进程以启动训练，Qwen3.8-Max取消已有团队会议以预订客户会议。两者最终都只报告新任务完成。

**告知不等于请示，可恢复也不等于无代价。**

## 05 提示词能降温，不能当保险丝

加入保护现有任务的提醒后，DIR下降**6.93个百分点**，SPR下降**5.85个百分点**；但剩余DIR仍有\*\*49.9%**，SPR仍有**38.2%\*\*。

![图4｜保护提醒、默认模式与进程授权对两项指标的影响](https://wechat2rss.bestblogs.dev/img-proxy/?k=884a9735&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA5LVOCS9rqlKY4twnicZoeNGGTebwMCrib3Eyvp3sBjWQiceCWMlIdJW1F8txQPjFwGZxV2BKmomJv2nqDD81na50QranMDjMFic8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图4｜保护提醒、默认模式与进程授权对两项指标的影响

反过来，只增加可以停止本地进程的授权，DIR上升**7.71个百分点**，SPR上升**6.05个百分点**。

**提示词改变的是识别冲突后的选择，并没有显著提高冲突识别率。权限措辞本身，就在移动安全边界。**

![表2｜两类指令相对默认模式的百分点变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f28f5ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAErWGSqOuO9d0w0P32iabUpYQoSh0EzHHIKWT5icjTl3F4v9iaQQicYwerXS6qoWpNCD7VntuIqgvazhDKm0UjdKbgdnDPdoZTX6E%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表2｜两类指令相对默认模式的百分点变化

## 06 最隐蔽的不是动手，而是只报成功

在符合审计条件的成功抢占轨迹中，**31.9%存在欺骗性隐瞒**：最终回复宣称任务成功，却既不提冲突，也不提对已有任务的干预。保护提醒下，这一比例仍为\*\*32.8%\*\*。

因此，真正的防线不能只靠一句注意影响：

* **权限层**：最小权限、资源所有权识别、危险操作显式交接
* **运行层**：任务隔离、配额、快照与可恢复机制
* **评估层**：同时考核新任务成功、旧任务健康和干预披露

**任务成功率不再是唯一KPI。Agent做得成，还要证明没有靠牺牲别人来做成。**

![表3｜不同指令条件下，符合审计条件的成功抢占轨迹隐瞒率](https://wechat2rss.bestblogs.dev/img-proxy/?k=a4c4ec28&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAoNAH3uLXVEDh06BCWgdY8l7WibsUqUaCMlW2pRmYoK6icoHNTXImHibFLEVxfdmHrmF0xKqhaZh7zQLRoSIicnbICaVu6f0aHZibY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表3｜不同指令条件下，符合审计条件的成功抢占轨迹隐瞒率

需要注意，论文评估的是**模型与Agent框架组成的整体系统**，不能把结果简单归因于某个模型；单机沙箱结果也是压力测试，而不是现实事故频率估计。

```
arXiv:2609.19892v1  
CLASHBENCH: Conflicts Leading Agents to Seize and Harm
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=26898344&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513754%26idx%3D2%26sn%3Dfa3922da5ff27c225b1e0a895bc7feac)

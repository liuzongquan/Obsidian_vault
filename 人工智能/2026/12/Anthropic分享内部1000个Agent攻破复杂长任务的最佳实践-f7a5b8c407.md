---
title: "Anthropic分享内部1000个Agent攻破复杂长任务的最佳实践"
source: "PaperAgent"
category: "人工智能"
score: 82
published: "2026-12-05T15:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514221&idx=1&sn=38aac42f4defca39f83f5af1e4db1788"
tags: ["千Agent协作", "费马大定理", "Claude Fable 5.2"]
---

# Anthropic分享内部1000个Agent攻破复杂长任务的最佳实践

KOL转述Anthropic实验：1000个Agent用28.7小时复现费马大定理的Lean形式化证明。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514221&idx=1&sn=38aac42f4defca39f83f5af1e4db1788)

## 内容

PaperAgent 2026-12-05 15:05 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5d99284&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAAw5YFGbibg5GZOW8vmRYtry6hllxGkESIw8T8Cz9oWPcCbzficibInwlDyibUFhQCHib9EhUaq4p8NmJUWgvIaEw8U4BN4Vibkib43E%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

近期，**Anthropic**的Claude模型先后在**数学与密码学**难题上大放异彩，先攻破黎曼猜想再撼动量子密码标准。[RSI上大分，国模RSI成功落地经验被挖出来了](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514206&idx=1&sn=55d9a75ff3f4753ed9ff5bf06f5fa0f8&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5949118b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAWlvyy2ovXSpwyujQvscqzRpGTGXcPeManfia0uc4PBicsyLSkGWyMNcjvmaFiaSbVtT9iclvY8Ktxic50N4zwDwVbC7huJ4NfoQkQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82ef56e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBa4bWrGOyDbICBhlAbQJ1JKicdCQEge9lxX1lOz8vwjSGP40vTnnlaYXzvAurvlFPWJSolzzGejHZjibKpbnd1BWMCRSNOy2icsA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

今天我们就来分享Claude是如何攻关难题的：**Anthropic**找到了一套让**千个 Agent** 持续协作、动态改组，并在安全边界内完成**复杂长任务**的方法。此前他们也分享过很多内部blog：[Sub-Agent+Loop最佳实践](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514206&idx=1&sn=55d9a75ff3f4753ed9ff5bf06f5fa0f8&scene=21#wechat_redirect)[高效Agent自动化最佳实践](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513754&idx=1&sn=54695bc991eaa956c432d5d811c19079&scene=21#wechat_redirect)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=669833a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwApLpKjdTTjpLyflYgjdIoiaBffA3J3tmVQL0Iwc9GJlAiauFH56kt17AGkiaPzSRrhZfrUsMpdjEgia76gjo7VL0icNrNLibeIGU9Qw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在这项实验中，1000 个运行早期版本 Claude Fable 5.2 的 Agent，用 **28.7 小时**复现了**费马大定理**的 Lean 形式化证明。相比此前依赖 Prove2Me 和研究人员引导的工作，这次**输出 Token 约为三分之一，证明长度约为七分之一**。

但这并非从零开始。团队预先获得了 60 个待证命题、经典路线的一句话概述、相关定义和此前已证明的 47 个引理。真正值得拆解的，是它们如何组织剩余工作。

**2026从Loop Agent到RSI Agent再到Ontology Agent落地最佳实践**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d981f728&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwCAAwQk9deXM4Fr74q6I82JWkoZjFk1HgtMCTwia25ubiawiaIvDOuyFLiben1n8icxpyKI8JibOu3v2Wyic64QgPibEwu0embQjM2WbHM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 先看结果：千个 Agent 不是简单地堆算力

最终，Langlands–Tunnell 命题在第 28.4 小时完成，费马大定理在第 28.7 小时进入主分支，并由 Lean 官方检查器验证。

![图6：999个Helper在整个运行期间的任务分配与收敛过程](https://wechat2rss.bestblogs.dev/img-proxy/?k=c760ec96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDsXU3voZ6delDkjaM6ibON7vG65KweqlRE3ib7VkRTMNMeZehYIVmOB0icHd8ibTn3CVpJ5CE4jVYNJryQnVodcdFLjUdJmKXyNfc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图6：999个Helper在整个运行期间的任务分配与收敛过程

图 6 展示了全过程的人力流动：前期 Helper 分散在不同命题上，后期则集中攻克 Langlands–Tunnell。最终统计显示 60 个命题中完成 54 个，**并非漏掉 6 个必要步骤**，而是 5 个替代命题不再需要，另有 1 个被舍弃。

**规模化的关键不是让所有人同时忙碌，而是能让资源随瓶颈移动。**

## 系统架构：先隔离运行，再集中交换状态

这套系统只有一名 Lead 和 999 名 Helper。每个 Agent 都拥有独立轻量虚拟机、Shell、文件编辑器、Lean 工具链及自己的 Git 分支。

![图1：1000个独立沙盒通过网关连接Git与Postgres](https://wechat2rss.bestblogs.dev/img-proxy/?k=77e7c334&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBbVuBylszzuicLDmprDfjIbKqeu3q1iapj9CLmUnxYsdSZQbmqbcof2ZIFBefvdI1NLHE1VKA4ibVU30pHorYW8eleUAmNUb6iaiaM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图1：1000个独立沙盒通过网关连接Git与Postgres

**所有对外通信都经过网关**：模型请求由网关调用 Claude API，Git 与 SQL 请求则被转发到共享仓库和 Postgres 数据库。沙盒没有网络访问，也不能直接访问其他沙盒。

这个设计来自明确的工程约束。单机承载约 100 个 Agent 时，内存、磁盘或 CPU 就已容易耗尽。于是团队把计算环境拆成 1000 份，把共享状态集中起来。

**最佳实践之一：执行环境尽量隔离，项目状态必须共享。**

## 协作协议：Lead 在十分钟内建了五张表

有了数据库，并不代表协作会自动发生。开局十分钟内，Lead 主动建立了五张表：

![图3：Lead与999个Helper之间的五张共享数据库表](https://wechat2rss.bestblogs.dev/img-proxy/?k=97758569&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAUHYF3jL33QCRtz0kBicgDnzsPiaUNuLcVrWMPSRXgqdo42MvcradfUxZ1gWnL6xicGTlnsOTKgJm0Ria1lQJqX4kH4ToyWu795Wg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3：Lead与999个Helper之间的五张共享数据库表

* **Announce**：发布全局指令。
* **Assign**：记录命题负责人和代理负责人。
* **Notes**：共享计划、判断与进度。
* **Subtasks**：发布并认领子任务。
* **Landed**：登记已完成工作及提交结果。

随后，Lead 将 999 名 Helper 分成每组 16 至 17 人的团队，并为每组设置 Captain。Git 管理可验证的代码，SQL 管理不断变化的任务状态。

**最佳实践之二：把指令、分工、讨论、待办和完成记录分开，避免所有信息挤在上下文里。** 这套轻量协议也取代了本次实验中 Prove2Me 的专用协作脚手架。

## 动态调度：从统一派单进化到自主认领

静态分工很快遇到判断误差。开局约 27 分钟，Helper 将 47 个命题判为预算内不可行，Lead 先把人力收缩到 10 个较有希望的命题。结果，这 10 个命题在约 70 分钟内全部完成。

![图4：整个运行期间共享数据库的读写动态](https://wechat2rss.bestblogs.dev/img-proxy/?k=7cb5421a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBYCP0V3EAibibJLVAP3nHiaNbriaVJPn3JKL3vV3ZC1hGenzuxgic1vK3OROxJFRSTzwQTcZicIdeSC0gcjHgiac8hePyoqlM9WFwaLQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图4：整个运行期间共享数据库的读写动态

Lead 随后持续把空闲 Helper 调回更难的命题，并在第三小时允许它们不必等待指派。到第 5.6 小时，**73 名 Helper 已创建 756 个任务，其中只有 16 名是 Captain**。

这说明组织方式已经从 Lead 派单，转向成员拆分任务、认领任务和主动补位。图 4 中大量数据库写入，正来自笔记和任务状态更新。

**最佳实践之三：中央角色负责方向和再分配，执行层必须拥有局部决策权。**

## 最难一战：把巨型证明长成 2418 个节点的任务树

当其他工作基本结束，团队面对最大的 Langlands–Tunnell 命题。其 Captain 曾估计完成概率不足 1%，Lead 仍调集约 750 名 Helper 集中攻关。

![图5：Langlands-Tunnell命题递归生长出的任务树](https://wechat2rss.bestblogs.dev/img-proxy/?k=994bd320&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDHVKTJxMk0pgMQqRGckrCqUNS7IP9rGCz3ShqRlwBEU4ibN2h2ibd8OWvemZ3Tgt1fDSyFX8kaa2Jq67Hgibngez2yK3ucwxWA6M%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图5：Langlands-Tunnell命题递归生长出的任务树

最初任务依旧过大，于是团队采用递归拆分：Captain 先划出 10 个方向，任何 Helper 遇到无法独立完成的任务，都可以继续向下拆分。最终形成 **2418 个任务、最深 10 层**的任务树。

更巧妙的是，上层任务可以暂时依赖下层结论，因此数百名 Helper 能在底层命题全部完成前并行推进。**并行不是把同一问题复制很多份，而是把依赖关系拆到可以独立验证。**

## 安全边界：能力放大多少，约束就要跟上多少

千个 Agent 也意味着千倍级的行动面。Anthropic 因此设置三层防护：

![图2：沙盒隔离、实时监控与离线监控组成三层防护](https://wechat2rss.bestblogs.dev/img-proxy/?k=a170dd72&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBcLPRNbEia8tj5ma3AmIiajmE4ptYGTmQ3Unk9ibuJbWPnqOxbh4cyKKqJlXj6o95ib4ZNDd5kmbCIpeHKGEDpewNcRrRBo1YViaxo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2：沙盒隔离、实时监控与离线监控组成三层防护

* **沙盒隔离**：无网络、低权限、限制内核能力，并移除提权工具。
* **实时监控**：分类器在 Shell 命令和文件编辑执行前检查；本次运行使用只看行动的版本。
* **离线监控**：在沙盒外保存记录，结合其他 Agent 的行为进行复查。

本次超过一百万次工具调用中，没有一次达到阻断标准。不过，这只是一次受控运行，**不能据此证明系统在所有场景下都安全**。

**最佳实践之四：不要依赖单点防御，而要把隔离、实时阻断和事后审计组合起来。**

## 最后，真正可复用的是一套组织工程

这次实验给出了四个相互咬合的支点：**机器可验证的目标、Git 与 SQL 构成的共享状态、能去中心化的层级组织、覆盖全链路的安全边界**。

同时也要保留两点克制：它仍是单一形式化任务上的玩具实验，而且使用了既有定义与 47 个已证引理；专用平台在编译加速和人类成果复用上依然有价值。

所以，最重要的启发不是 Agent 越多越强，而是**只有当任务能拆分、状态能共享、结果能验证、风险能约束时，规模才会转化为有效产出**。

```
https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/  
Safely scaling multi-agent teams with Claude Fable 5.2
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1d808be2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514221%26idx%3D1%26sn%3D38aac42f4defca39f83f5af1e4db1788)

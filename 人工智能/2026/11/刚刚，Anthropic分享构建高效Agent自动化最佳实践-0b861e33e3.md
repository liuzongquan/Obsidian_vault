---
title: "刚刚，Anthropic分享构建高效Agent自动化最佳实践"
source: "PaperAgent"
category: "人工智能"
score: 72
published: "2026-11-16T11:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513754&idx=1&sn=54695bc991eaa956c432d5d811c19079"
tags: ["Anthropic", "Agent自动化", "每日简报"]
---

# 刚刚，Anthropic分享构建高效Agent自动化最佳实践

介绍Anthropic两篇Agent自动化博客，含每日简报场景的架构、开源代码与调度记忆护栏设计。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513754&idx=1&sn=54695bc991eaa956c432d5d811c19079)

## 内容

PaperAgent 2026-11-16 11:30 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5d99284&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAAw5YFGbibg5GZOW8vmRYtry6hllxGkESIw8T8Cz9oWPcCbzficibInwlDyibUFhQCHib9EhUaq4p8NmJUWgvIaEw8U4BN4Vibkib43E%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

让 **Agent** 定时运行并不难，难的是让它**每天稳定交付**，而且不重复、不遗漏、不越权。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d93646b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwDllhqjm3wK9hHA9fVEWaicDZ95uOmicH1c2SbtBwO70ffAeE4emcTicLiaq6xGoV4UGPGgGPjGEuL5QQZ6p0gzicerMGYlYGtib5ib6g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60384c3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCpicX3Mrqrqndia2Ly1XXsmBtNgiaUdgTeln3fSpKKFqDibbHpU9VEt0tZNf1Nk9ian33ZJ2VEdibmZYF8yOpZD8Smr9hCVLO971oIo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

building effective agent automations

**Anthropic**最近连发了2篇常驻高效的Agent自动化技术blog，第二篇给了完整场景参考实现，很有价值：每日简报。它按 schedule 读取 Slack 和 GitHub，跟踪上次运行后的变化，再把值得行动的内容投递到 Slack。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0421f0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDBl19nF5BnEBl0ib1gA1zWcWsEiavv3qXAjvMuXdX2fGOVpwbgUfyicH0rJzV1oupianPn0mQIJnjiaDcibOicicvenKcQyFjUyUNUFvI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

可参考的**Code已开源**，提供的文件包括**Agent、其环境、内存存储、存储库和部署**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c0904ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDicmqFThTofibcwwT6NvBHLpx6bSlM2EK8BF2eCGSLeoyia3IljGnyOMKNpCqmCSmic1Xntt4Y7t9HbzR8t9fnPDTdamLWH0oicX3s%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

它把一次模型调用，变成一条可持续运转的工作流。

## 一、先搭闭环，再谈智能

这套系统由六个部件组成：**信息源、唯一投递目标、Agent、调度、记忆和护栏**。调度负责唤醒，Agent 负责判断，记忆负责衔接每次运行，护栏则约束权限与成本。

![图 1｜每日简报 Agent 的总体架构](https://wechat2rss.bestblogs.dev/img-proxy/?k=16745428&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB7nfrstg4Z2AEibmMng4bvWDrpjjpBmHmpRkngPOJxbnkiaz3t0e6EJz00RAyOFvrV8o7bV4Qe62saXPqWaVbAs9tibictkFs7MicQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 1｜每日简报 Agent 的总体架构

这个划分很关键。自动化不是把提示词交给模型就结束，而是让读取、筛选、投递和记录形成闭环。模型只是其中一环，可靠性来自整条链路。

```
来源（Sources）—— 一个带名称的读取位置列表    
目标位置（Destination）—— 智能体可写入的唯一位置    
智能体（Agent）—— agent.md 中的模型、工具和运行步骤    
调度（Schedule）—— 一个 cron 调度    
记忆（Memory）—— 你的偏好以及智能体自身的记忆    
防护措施（Guardrails）—— 在智能体仅进行读取的地方提供只读访问，并设置每次运行的花费上限
```

## 二、读取信息，必须知道读到了哪里

很多简报 Agent 会直接读取过去 24 小时。看似合理，实际运行一晚就会出问题：任务延迟会漏掉内容，提前运行又会重复推送。

![图 2｜信息源与凭据、书签的设计](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ffab246&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC9zfzTTBoNQibwicPaIQibW5rMmMSBUgI3Lgy6DMPSFbXgu0L4KeUiaJN3OblabWa7kjxuibgdSfmfoZUSVw8p3tRjS2g4XUQzichm4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 2｜信息源与凭据、书签的设计

Anthropic 的做法是给每个信息源维护一个**书签**。每次只记录已读内容的最新时间戳，下次从书签继续，读取窗口随实际运行情况伸缩。

异常也不能静默处理。某个来源读取失败时，书签保持不动，其他来源照常生成简报，同时明确标注本次哪些内容不可读。凭据则放在 Vault 中，沙箱只接触占位符，真实令牌仅在访问白名单主机时注入。

## 三、投递成功，才能推进状态

自动推送最容易制造两类事故：没有送达却更新进度，导致信息永久丢失；不确定是否送达就重试，导致读者收到重复简报。

![图 3｜投递目标与送达确认机制](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2a825bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwDaNePaQyafLB4vZZKicvCYfUg1qOpAmnibibT03mtmbuicTd41W63sKgK1kLgtzUySUYUFOSx4GLkhRpLBBTSHibT6oIcyyvmzDEsA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3｜投递目标与送达确认机制

这里的顺序非常严格。Agent 先检查当天标题是否已经存在，再向唯一的 Slack 频道投递。只有 Slack 返回成功状态和消息 ID，才更新书签与已报告账本。

如果结果无法确认，运行记录会标记为**可能已经投递**，其他状态保持不变。这不是多一步记录，而是在用确认机制守住信息不丢失、不重复的底线。

## 四、Agent 的核心工作，是筛选与复核

在 Managed Agents 中，Agent 是一份带版本的配置，包含模型、系统提示和工具，每次按既定步骤运行后停止。参考实现还特意关闭了通用网页搜索与抓取，让注意力集中在指定来源。

![图 4｜模型、提示与运行步骤组成 Agent](https://wechat2rss.bestblogs.dev/img-proxy/?k=fb0af097&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAaPKCOET9QfXuN6yzHGCpN3yl4bBUAjZfeMKsky7ULaibysx9YHSibGias9V6SEuS3ROYHSaPboG2ic5BfAY3cuvicUS0kLPYQyqmM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 4｜模型、提示与运行步骤组成 Agent

筛选标准也很克制：**只有今天需要行动，或者会改变既定决策的信息，才值得占据一行**。不确定就舍弃，仍在等待的事项只更新进展，不当作新闻重报。

*agent.md*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8a07c23f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDuuGjUslPPmscYE7vErBJOu3LSJUibvuqDQDkYk8ibAWBhic9knrFPdicucUDibVTlokGezI6A4PIPMY6bLg4gVbY8R6LMPZkSBs8g%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

更重要的是，投递前还要重新检查实时状态。已经解决的内容直接移除，发生变化的内容及时修正，无法确认的内容不再断言。链接也来自原始数据字段，避免手工拼接。

## 五、调度不只管几点，还要管时间语义

Agent 配置本身不会自动运行，真正启动它的是 Deployment。每次触发都会创建全新会话，并挂载指定的环境、凭据、记忆和预算。

![图 5｜Deployment 按调度启动全新会话](https://wechat2rss.bestblogs.dev/img-proxy/?k=22c51c1a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwCmogOlSzicJrWiaSMicD3BIkUIg20H7IeT3wPr4vs4XHiaTaO7Opqsvddwffzl5iahuTIjDQ7ZibJ4UNeJoEdf5Tjru1yRa5KP0M0k4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 5｜Deployment 按调度启动全新会话

一个容易被忽略的细节是**时区必须出现两次**：调度字段决定何时唤醒，输入指令还要告诉 Agent 用哪个时区理解今天和昨天。否则服务器时间正确，简报日期仍可能算错。

*deployment.md*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac507331&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwBELEdJPWrgWhAHLOCO2ibJbsUMv37H5xn0GHfiaAYTYd60Yp6lmmajkEoSQvwKNtsuLvIsyW7o8A1PECHeOibmur3DOrsia5Ldbh4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这也说明，生产级自动化需要明确每次运行的上下文，而不是依赖模型猜测环境。

## 六、记忆要分权，简报要报变化

全新会话意味着上次反馈不会自然保留，但把所有历史都塞回提示词，又会放大过期信息。参考实现因此拆成两类记忆。

![图 6｜偏好与运行状态分属两类记忆](https://wechat2rss.bestblogs.dev/img-proxy/?k=3d46652d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwAOw68VSpjPllMXxbjtVxOSTGZByqYpiastZkwxdNoaHryvv1ahcCFmn5pYwe8uIFsAB2zMm5T2yCjtmzvIAUaosMNzibX0jQGaQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 6｜偏好与运行状态分属两类记忆

**Preferences 由读者维护，Agent 只读**，保存来源、排除规则、篇幅和停止条件。每次运行都重新读取；读不到就停止，而不是退回旧默认值。

**State 由 Agent 读写**，保存书签、已报告账本、运行记录和来源特性。账本通过稳定 ID 识别同一事项，后续只报告状态变化。记忆由此成为增量协作的基础，而不是重复内容的仓库。

## 七、边界写进系统，自动化才值得托付

后台运行没有人工逐步确认，权限就必须预先收紧。GitHub 令牌和偏好存储保持只读，网络只访问白名单主机。Slack 令牌兼顾读取与投递，因此机器人只加入确有必要的频道。

成本同样需要硬约束。初始预算可设为正常运行的**3 至 5 倍**，再依据真实消耗收紧。触及上限时任务会暂停而非报错，所以还要监测运行状态，避免把暂停误当成无事可报。

这套实践给出的答案很清晰：高效 Agent 自动化并不取决于模型做了多少，而取决于系统是否把读取进度、投递确认、记忆权限和失败边界都设计清楚。**让每次运行可接续、每条规定可执行、每个结果可确认，才是从 Demo 走向日常生产力的分水岭。**

![图 7｜权限、成本与运行监测构成护栏](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c34ae06&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDfkXueKezxnYcDkzOtsOciczsW7wWq8G8R4r7ZOjTWvCMP4QG66C75H4mPKBukSMSkVuPxibkibgNz74Via4dWicE5TSa96hosQWm8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图 7｜权限、成本与运行监测构成护栏

```
Building effective agent automations  
https://claude.dev/blog/building-effective-agent-automations/  
https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/daily-brief
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7b72f6aa&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513754%26idx%3D1%26sn%3D54695bc991eaa956c432d5d811c19079)

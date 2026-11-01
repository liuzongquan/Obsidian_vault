---
title: "王炸，DeepSeek开源Super-Agent技术架构"
source: "PaperAgent"
category: "技术工程"
score: 82
published: "2026-11-01T00:01:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513217&idx=1&sn=5a1ddd1f3cdba67074dd23b66325cf14"
tags: ["DeepSeek", "Super-agent", "事件驱动"]
---

# 王炸，DeepSeek开源Super-Agent技术架构

DeepSeek发布《Super-agent设计探索》长文并开源原型，用事件驱动与存算分离接管会话管理。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513217&idx=1&sn=5a1ddd1f3cdba67074dd23b66325cf14)

## 内容

PaperAgent 2026-11-01 00:01 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5d96e3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCzicBmRLPJxfDBzH3icyw01nQ05ia2GGJ5nMOhU6kDaDicIM2VIqlesHSHXvdsxstmkgLVNfy5oaFreU45LY2Z770a0cibnSWfWtF0%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

刚刚，DeepSeek发布长文《**Super-agent** 设计探索》，系统拆解了**下一代 Agent** 的完整技术架构，并开源了原型项目 **dsh-superagent-prototype**。[刚刚，清华&微软打通了AI交付最后1公里](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513152&idx=1&sn=6322f0e2b8b01a1d4d3942b6979b8ee7&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98b7f7b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBxy3jLCd2Gy3HJLUD9UaeL5XBOloS5dn9T57eV9icS0h8diaicqd4rcUs66aMZficsicSGwJp2l68W7vzRg74wicViaAKslDJJgJym2k%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

用计算机系统的经典工程思想（存算分离、事件驱动等），把会话管理和上下文同步从用户手中接管到底层，让 Agent 从单次会话的工具演进为跨信道持续在线、主动推进任务的自主协作者——瓶颈已从模型能力转向人的注意力，架构要为注意力松绑。

*dsh-superagent-prototype整体系统架构*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bda20fb9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwBwpFVBiaic26ZWhgSHRnaXbvyyXPubWCN5dpR5guRicbSzwAPDfqDMHFCW9ujYPNz06EfdILWWnPIvn4p9A52heMB8BFRhAgalibA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 为什么需要 Super-Agent

现在的主流 Agent 都以单一 Session 为基本单位，会话之间彼此独立。据 DeepSeek 观察，一个人通常只能同时跟进**3到5**个活跃会话。意味着单任务的上限取决于模型能力，而多任务的上限卡在人的注意力上。

![同一个任务在 IM 群聊与 GitHub Pull Request 评审之间连续推进](https://wechat2rss.bestblogs.dev/img-proxy/?k=b53a3ea4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAib17uuDXcKGTicUWicg1Gv5Rb6CuxoElffqoGxjXG9LfeQGhVPBcxrqEf0VyRMveicYA8vadQPbT6HooPmeKWeicKR4B42seD9bJk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**Super-agent** 要打破 Agent 与单次手动会话的绑定，让它成为一个跨会话保持上下文、同时推进多项任务的连续实体，具备四个基础特征：连续、高效、主动、持久。

![在公共群聊中静默监听，无人 @ 时主动定位根因并提交修复 Pull Request](https://wechat2rss.bestblogs.dev/img-proxy/?k=37dfbe00&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBtWluFxrQzNrNOfdtbZc9oUbgn6xVpeXco5vLo8iaNdVaFOSOT5beQ334p2zwRJcfyF3icibUBicu8z9SDPgAIFicD9qEpaV6r4CV8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*dsh-superagent-prototype的Prompt设计原则*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=25388670&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwATsCGcBavp5WYmrdNF2Z9EBjylSu4ibsKcCn7g1oiaPj3zfpIUeQh8JmuQ76GUrpqc7HDqSzBfZqcZd1b6R18jtkW4aGnS1Hf8M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 一张图看懂整体架构

支撑四大特征的是**五个模块**：**双层架构**兼顾连续交互与高效并发，**事件驱动实现主动响应**，面向人的交互让**体验自然**，计算、状态与环境的分离加上 **Watchdog** 实现跨设备持久在线与异常自愈。

![Super-agent 整体系统架构，标号 2 至 6 对应原文各章节（](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e6cd485&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBZc5B2UGX1oia6JfkD9Kvv8qDRQ8npMTIkpNQLibCm4gtBm2pzh3jWib9Tj46zibabkOF9icpjDkauydwI0HB4puic1MMWskK1OTeZ8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Super-agent 整体系统架构

## 双层架构：Router 统筹，Worker 干活

底层的根本矛盾是**连续性与吞吐量不可兼得**：所有事件塞给一个会话，吞吐上不去；每个事件新开一个会话，全局上下文就散了。

![双层架构，Router 层统一路由与对外交互，Worker 隔离并发执行（](https://wechat2rss.bestblogs.dev/img-proxy/?k=bc8a2755&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAZyS4Fk1GTWTCLDicVFzzuia3sGFffc5S9II834zBCoBoicRicVXWGaTWROja3FwBcN6hdvMnH9Aq0CuARaauwSaqwiaAObjPYYibFY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

双层架构，Router 层统一路由与对外交互，Worker 隔离并发执行

**解法是拆成两层**。Router 层常驻，统一承接人类交互与任务分派，充当全局的序点、协调点和记忆，只调度不执行，甚至可以不挂 Bash 工具，用轻量模型即可兼顾速度与效果。Worker 层由上下文彼此隔离的会话组成，挂完整工具、配最强模型，专注把单一任务做好。

## 事件驱动：从被动应答到主动出击

群聊消息、邮件、日程、代码审查评论、CI 结果，这些环境事件统称为 Trigger。围绕一条 Trigger 的生命周期，系统设计了四个递进的机制：

![两级过滤](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5a094ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDzwcvXicb3r9plMeia4jxezaL6jE89DhsOSgCUyOiayWMMkWplrxDiav93OflLYFkmWWbLH8VGKojmIk1JiaibM4LR80IUDLqR9U51I%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

两级过滤

* **两级过滤**：程序层策略作为 Fast Path，用确定性代码快速准入，先滤掉大部分噪音；候选事件再交给语义层 Slow Path，由 LLM 按提示词判断要不要行动。
* **订阅与直通**：同一 PR、同一话题下的连续事件构成 Thread。Worker 订阅 Thread 后，后续事件由程序直通，不必再经 Router 转发，全局节点只负责新任务冷启动。

![同一个 IM 话题或同一个 GitHub Pull Request 下的连续 Trigger 构成一条 Thread](https://wechat2rss.bestblogs.dev/img-proxy/?k=744eb53c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB4SFOrhzvRPClc9agW0AZoJpm0PgacRyibDk9DdoZu0Db8crMic6oGG28eoSF9Jjj7fh91Nuvr6pXKlJcvLxaQZ56wrxwMyW694%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

同一个 IM 话题或同一个 GitHub Pull Request 下的连续 Trigger 构成一条 Thread

* **Inline & Spill 与链式召回**：控制上下文注入密度，下一节细说。
* **投机执行**：在结果不确定时就在后台提前尝试，有价值就交付，没价值就丢弃。用户群还在讨论方案时，修复 PR 已经提好了。

![初始事件经 Router 创建 Worker 并建立订阅，同一 Thread 的后续事件直通该 Worker](https://wechat2rss.bestblogs.dev/img-proxy/?k=4a86cc72&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA8S7CKTO3PoyAKicRK7D0STMHkrxcyGNMiaVWnibXfQsYqk19k96v4MDTU7jjHq6zc7aJ7Fv4NLwQNsy4HaThY9gufHR2ZiccicsoY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

初始事件经 Router 创建 Worker 并建立订阅，同一 Thread 的后续事件直通该 Worker

## 上下文管理：把窗口当 Cache 用

系统输入从人类逐条提示词变成了持续涌入的环境事件，上下文窗口成了最稀缺的资源。借用**编译优化**的思想：Inline 把近期很可能用到的信息直接内联进窗口，省去工具调用往返；Spill 把超长内容留在窗口之外，只保留引用或摘要，需要时再读。

![链式召回](https://wechat2rss.bestblogs.dev/img-proxy/?k=d25c4906&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBVxFicYpcs9jKnYQjibtJLkoK6YNKUialC3NghHvbnAkGJMZ3qwUic0U1EJtyPrHtvBZdvVxhN77Ikqjer6tUvPf6tGIp1zn2HlTk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

链式召回

## 全双工交互、存算分离与 Watchdog

**异步 ReAct Loop**：经典 ReAct Loop 在调用同步工具时会阻塞，会话无法响应新输入。改为异步 start() 和 stop() 后，模型调用 start() 立即收到已启动的返回，后台执行结果作为新事件投递回会话，前台对话与后台执行彻底解耦，从半双工变成全双工。

![经典 ReAct Loop 与异步 ReAct Loop 对比，](https://wechat2rss.bestblogs.dev/img-proxy/?k=64e291f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC1I2zic16SfGel81yia6kH1Tj0C7jYm4cYTICsy76y3dqibOJY8nib4iaiaW0XlicoCDr9zIebycpNXfDoJ2jJ8nCI4ImvJibQuNqz7zI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

经典 ReAct Loop 与异步 ReAct Loop 对比，

**存算分离**：推进 Agent Loop 的计算放进云端无状态弹性容器，会话状态存入数据库；重状态的执行环境留在原地，端侧只跑一个不保存会话状态的轻量 daemon。这一思路与 Anthropic 提出的脑手分离一致，并支持 BYOM，即把用户日常使用的开发机直接接入云端 Agent。

**Watchdog**：主系统之外配置独立的 Watchdog 会话作为外部控制回路。它不只盯进程存活，还会用模型判断各 Worker 是否有实质进展、方向是否跑偏，维护者甚至可以用自然语言让它在线修正主系统的提示词和触发规则。

![Agent Loop 与持久化状态在云端分离](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c53a25b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBvL2Qk4qibmicGba8icpHEibRgONc0l8gp5V28ibFkMqic6fON2K2tAA3TDEy6ppMRN1sPz1Y8PK2sdPwJlL8Q7Nj0icB0XlRjFc2SZ0%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Agent Loop 与持久化状态在云端分离

## 实验数据：更快、更稳，代价是更多 Token

消融实验用群聊和 GitHub CI 消息流驱动四种方案：单次实验约 300 条消息，其中约 20 条是工作请求，每种方案重复 5 次。

**Super-agent**的任务完成时间 p50 / p95 分别为 12.4 / 15.7 分钟，显著优于单 Session 加 Subagent 工具的方案。后者非常依赖提示词和模型临场判断：中性提示下，5 次运行一次都没有委派 Subagent，所有工作挤在主会话里不断被打断，p95 高达 29.5 分钟。

![工作请求的累计到达曲线与四种方案的累计完成曲线，](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef8256f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAAibsL3nmkHuhVFCPx6HQ4iaCTEA4VribDM0e5HyEPvYibiaIoyfnhpxWAibOnHadB4d666icYJ3iaQvO5cJvzfSKvPE9V6dAY7T9yIH4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

工作请求的累计到达曲线与四种方案的累计完成曲线，

**代价是 token 消耗更高**：Super-agent 单次实验读缓存 token 约 2323 万，单 Session 方案约 605 万。而去掉直通机制后，完成时间几乎不变，但 Router 的决定量增加约 30%，token 消耗涨 37%，直通省的是实打实的开销。

![四种方案的任务完成时间 P50 / P95 与单次实验读缓存 token 对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c85515c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCkQzArYsficFf1O7iajyEC58Xictlg8UQOSlxvNUpFicicWmaia1E34abNRq5JfGuYenFkhbaiaIgWJpGPRoPwtiaPhIIGAicD0ZRzTcAc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

四种方案的任务完成时间 P50 / P95 与单次实验读缓存 token 对比

**Router 层的批处理压测同样亮眼**：Trigger 到达速率从每分钟约 1 条提升到约 40 条时，平均 batch 从 1.0 升到 2.8，而单次请求耗时仅从 2.5 秒增至 3.9 秒，单个决定分摊的推理时间从 6.4 秒降到 1.6 秒。也就是说，事件越拥堵，积压自动合并带来的吞吐红利越大，单个常驻 Router 在目前的团队规模下完全够用，不必过早水平切分。

![不同 Trigger 到达速率下的 batch 大小、单次请求耗时与单个决定的分摊推理时间](https://wechat2rss.bestblogs.dev/img-proxy/?k=0fad3fe7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCPb6sqibPibMbYzcmZLISibOF4RA8lpxOlLTiaX0XmiceV5N16nJYXy8sawS6jbdbD0HjbcodkR25oakX0bJWeKGZELcVvUMst93yc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

不同 Trigger 到达速率下的 batch 大小、单次请求耗时与单个决定的分摊推理时间

## 最后

随着模型单任务能力越来越强，生产力的瓶颈正在从模型转向人的注意力，**Super-agent** 的思路就是让系统在底层接管会话管理与上下文同步，把人解放到更高层的决策与验收。

![群内还在讨论解决方案时，Super-agent 已在后台提交了修复 Pull Request](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a5a183e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCeeAicW7fg78xIV1Xo4SOdibad2tlBRQ0pVUWz3lbUtrDrdcaqBtAx3WicMnjGufn0ibibQvla70ictmEzPIyA5z2V8VvddCEaxKDQw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

群内还在讨论解决方案时，Super-agent 已在后台提交了修复 Pull Request

[刚刚，清华&微软打通了AI交付最后1公里](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513152&idx=1&sn=6322f0e2b8b01a1d4d3942b6979b8ee7&scene=21#wechat_redirect)

```
https://github.com/deepseek-ai/dsh-superagent-prototype/tree/main
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=72d0b9b1&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513217%26idx%3D1%26sn%3D5a1ddd1f3cdba67074dd23b66325cf14)

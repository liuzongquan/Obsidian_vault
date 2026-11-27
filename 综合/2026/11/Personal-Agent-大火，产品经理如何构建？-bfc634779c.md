---
title: "Personal Agent 大火，产品经理如何构建？"
source: "人人都是产品经理"
category: "综合"
score: 75
published: "2026-11-27T11:44:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651935243&idx=2&sn=e699c4d89323d1477769df99fc86271a"
tags: ["Personal Agent", "Proactive", "字节小豆"]
---

# Personal Agent 大火，产品经理如何构建？

结合字节小豆、Grok Bot、Muse 等产品，梳理主动型 Personal Agent 的触发、决策与推送架构对产品经理的影响。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651935243&idx=2&sn=e699c4d89323d1477769df99fc86271a)

## 内容

张佳 2026-11-27 11:44 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9900335d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQH4j6jzjGD4zJgeKB6nFiawK2vVRM2dJWmQvEAKpziagvGLRPILSfGCbWvRPpOh22UiaOcbhJzrZVibNAyKmfjfZwdTYSVjzRcoY6c%2F0%3Fwx_fmt%3Djpeg)

昨天字节发了 Personal Agent 产品 小豆，我所在的微信群都在求码，可见爆火程度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d105f47e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZiaSb3gIoHpGwibXOibPJ7Ndia25bseBPrXN7E0Y6Xorb1lVQxeLpcEyJydTe0CatdLWDXNZ3G9ej7t68ic2Oc81xdzE6A8I27n9cia4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D0)

昨天字节发了 Personal Agent 产品 `小豆`，我所在的微信群都在求码，可见爆火程度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cac9d414&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZhqCjmXgicmsR2DARia8b0TicUfpLMXx55pvTn9If5ia916uicvHcg7hcNIonm2tsw0rFIjuD1o9Iq8FcSnn6qicS2fxXKEjTMBN0peY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

腾讯、阿里也都在十一之前就“流出”消息说已经组织团队开始开发了。

原因是海外 8 月份这个“玩法”就已经开始火起来了，先是 Grok Bot，然后 Meta 旗下的 Muse 霸榜 Apple Store 长达一个月(现在还是第二)、OpenAI 发了 Dots、Claude 发了 Duet……

月初开始，DeepSeek、Claude、LangChain 几个团队陆续分享了关于`主动型Proactive`、`Personal` Agent 一系列工程实现。

这套“玩法”，不出意外会成为接下来 AI 产品的主流：不一定是 Personal，但不管 ToB 还是 ToC，都得**主动**。

这篇文章，结合几篇最近爆火的 Personal Agent 工程的相关文章，帮各位产品经理们做一个“对齐”。

## Personal Agent 是个啥？

需要关注的关键词不是 `Personal`，而是 `Proactive` —— 主动干活。

Today 的产品负责人在某一个博客里用过一个词特别好：非托管任务。

也就是，这个 Personal Agent 不像 WorkBuddy、豆包工作一样，需要你打开客户端-创建工作区-准备资料上下文-发送任务；而是你安装注册完以后，它就开始自己找活干，你不需要绞尽脑汁找活托管给它。

“不就是更多的定时任务？”

可以这么理解，但不应该这么粗糙，因为定时任务意味着**人要投入精力去安排这些定时任务**，这就不叫主动了。

可靠的 Personal Agent 应该是：自己探索可见上下文 - 建立触发事件 - 等待被触发 - 决策是否作业 - 决策是否给用户推送。

也就是，Personal Agent 的主动性是它自己构建的，就像 Agent 的 Loop 一样，只是它这次接到的任务是“成为一个 helpful Proactive Personal Assistant”。

(套娃了，你可以停下来理顺了再往下读)

要实现这样长期稳定的 Agent，背后需要一整套全新的架构和工程策略。

而这些策略，不会只用于 Personal Agent，它们一定会被内化到办公 Agent 及周边配件、连接器、Skills 中。

所以，不管你是不是在做 Agent，只要你是个在做产品的“经理”，你都应该提前搞明白这些东西。

你可以等读完了文章再回来看下面这些可能会带来的改变：

• 交互入口从输入框变成事件，记忆从聊天记录变成用户画像，界面从聊天变成任务列表，交付从“给答案”变成“替你动手”

• 做客服、做审核、做内部工具，会被问：为什么用户每次来都要重新说一遍？为什么不能它自己发现？为什么它不能直接办好？

• 你的老板很快也会问：能不能让我们的产品也“主动”一点？这时候你至少得知道，主动不是加个推送、加个定时任务

开始吧。

## Personal Agent 全景

一个主动型 Agent 的完整行为，大概就是转一圈：被事件唤醒、判断、动手、开口、记住。

你的回复、反馈，会成为优先级更高的事件，甚至升级为记忆、规则，也就是 Personal Agent 越来越懂你。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=262162d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZj4Ia60kMsyk4DcHkPwkQWTicxdhsuun00OkI4QWyyJFX1SRDpnlOLtibwVtjWgVJQmAVnu37DtE16DKhzSnyZXxOdIQfXR3Qpg8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

再加上“它怎么跟你相处”、“你怎么知道它做对了”，一共七个问题：

1. 它怎么“一直在线”？

2. 它怎么决定管不管？

3. 它怎么同时处理很多事？

4. 它怎么越用越懂你？

5. 它凭什么敢替你动手？

6. 它该在哪儿、说多少？

7. 你怎么知道它做对了？

当前已有的任意一个 Agent 框架，都可以通过优化 Harness 或者安装插件来解决这些问题，核心的命题是“怎么魔改”。

接下来的内容，整合自以下内容，如感兴趣可搜索原文查看：

• Anthropic，《Building always-on agents》

• LangChain，《What We've Learned Building Proactive Agents》

• Langfuse，《Evaluating proactive agents》

• DeepSeek Harness 团队，《Super-agent 设计探索：迈向更自主的 Agent 系统》

(这几篇文章的翻译、拆解可以在 AI产品经理上下文知识库查看)

## 如何持续在线

持续在线非常简单，年初爆火的 OpenClaw 已经给出了解决方案，把 Agent 做成系统常驻进程；或者使用任意 Agent 的 `Headless` 模式随时给 Agent 下发任务。

所以，先破除一个误解：Always-on 的不是 Agent，而是 Agent 外围的 Harness。

Agent 的大部分时间在“睡觉”，有事发生才醒一次。醒了要么是历史任务继续干、要么是在一个全新的会话里把事做完，做完、交付、继续睡觉。

这里开始出现第一用词的差异：常规 Agent 是“打开、开**会话**、干活”，Personal Agent 是“**事件**触发、干活”。

用“事件”这个词，就可以把 Agent 做的非常丰富：可以是用户地理位置变了、可以是到时间了、可以是用户点击阅读了、可以是运动数据更新了。

似乎很简单对不对？其实不简单。

如果以上事件，同时触发了 Agent，它应该怎么办？

• 挨个还是并行执行？

• 执行完每个事件单发一条，还是攒一攒处理一下一起发？

• 任务涉及前置 Context 怎么办，去哪里找？

• 每个事件一个独立 Agent 还是找一个大管家协调？

Claude、DeepSeek、LangChain、Langfuse 面对这些问题，给出的解决方案竟然大差不差。

## 如何干活

先盘 Agent 把事件处理掉的问题。

Claude 是搞一个“收件箱”先存储所有事件，由 `handler` 判断事儿要不要做，要做就激活 `worker` 去执行。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5612029&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZgtGlK2ic7nhrhob9arrANpLDweS007DlJRb9HhruloUmgd0IIjoRckJLh7iaKeKQGllqh0amBdReicCIXI3jUuWTgk3h9biaIvDJ8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

Worker 干完活以后，不是把结果直接发给用户，而是有一个“发件箱”用来存储计划发给用户的信息。这样用户侧就不会连续甚至同时收到大量任务的反馈而爆炸了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd92c54e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZgkV6a0T9I9klGjDneia4ks1y04K5JWLo9zWsIbmwYibwrVt1XM441YqicXZwaoXfqlSlBVXVwoFyrPhSeQiaVu0gpPvTcHG9IkKF0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D4)

DeepSeek 是设计了一套 Router + Worker 机制，先通过程序对事件进行筛选，符合条件的丢给 Router 判断要不要做，要做的给 Worker 去执行，Worker 干完了回复 Router，再转发给用户。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b062f2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZiaadBokfXxj98JurznMbfzbcmc5ar3sEtoDo1Dv9dM9CyvT4Atic6VCmmKszqPlLnSLDeeiawiayPf2Hf2vYbj4opj54R4YboibK3c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D5)

如果在这些机制里再加一个“闹钟”定时器，让用户和 Agent 都能用来把一些确定需要定期、重复做的任务配置进去，真正的“主动型”就差不多了。

## 哪些该做？

“该不该做”比“怎么做”更重要，否则你的 Agent 账单会炸掉。

这个判断显然也不应该是由人来判断的，否则又回到“托管式”办公 Agent 了。

DeepSeek 在他们的 SuperAgent 架构设计里，做了两层：

1. 先用程序根据规则判断要不要把事件信息给到 Router Agent

2. Router Agent 对收到的事件信息进行审视决定要不要派发下去

示意图跟上面的一样，可以再去看看。

关于具体的判断规则，DeepSeek 给的原型示例比较简单，因为选的是个飞书+Github 自动盯建议的 Agent，筛选逻辑就用了简单的“谁发的消息”、“有没有@我”两个规则程序 + Router 的提示词。

Langfuse 分享的相对详细一点：所有事情默认不干，只有干完值得打扰一下用户的事才动手。

他们甚至表示“Being too eager or going too far is a core risk”

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6164c1de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZiaJL34a1r2gjkjh6Jc6jhPbhOQ255WA8QlJYdVWONplLMz3MFe2CZaxfxZiaic6aVNK1KP9gibvppLbNYVL1ssHlMxWSTsRHwoRVg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D6)

至于做到什么程度，它们分了四档：通知、建议、请示后做、直接做。

越贵、越不可逆的动作，门槛越高，即处处设卡不让 Agent 干。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d51b9ff4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZgamroCIhrbzH1kFp0pibKjg4hBokzgBBNGgiacufdWlfBJzhUWVfk631kqLoeQJIFMznVRvPicOh77bAa3Rhxenz61HY0EEYGLjs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D7)

关于权限的问题，即便他们不分享各位资深产品经理们肯定也知道“不要给 Agent 凭证”这种。

Claude 分享了一些权限经验，读来都是废话，直接跳过了。

## 任务 Context 怎么整合？

不是所有任务都是从零开干的，大部分活可能是共用一套上下文，甚至需要结合其他任务的上下文。

DeepSeek 分享他们的 SuperAgent 时给了一个用 `Thread` 组织上下文的方法。

同一个 IM 话题、同一个 PR、同一封邮件下的连续事件是一条 `Thread`。Router 为 Thread 创建 Worker 后，后续事件直接进这个 Worker，不再经过 Router；Worker 也可以通过订阅查询这条 Thread 的历史。

进入 Worker 的上下文分两层：近期、强相关的直接内联；长内容留在外面，只给引用，需要时再顺着 ID 展开。

现在大部分 Agent 框架都支持跨会话查询了，也就是当前作业的 Agent 可以去查询其他 Agent 工作的会话消息。

LangChain 分享的 Agent 经验里，每一个 Agent 醒来都是空状态，通过连接器从记忆里拉取上下文临时拼接。

Claude 任务上下文跟记忆是同 level 处理的，用一组文件存：`instructions.md` 放指令，`notes/` 放关于用户的信息，`progress/` 放任务进度，`reported.md` 放已经说过的话。

每次运行加载索引和指令，具体笔记按需读。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c1ba93d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZj69nCbk2fD13XjNkqNaibrmTLo3BlsETxQlEKpbbWtD3IC76pERnDXCZw1rUREdR5aY4FOeobiby0qTtpuShJnoCgnr9xXlwwibE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D8)

相比于“用户启动、按工作区作业”的办公 Agent，全靠 Harness 自运转的 Personal Agent 在上下文构建方面要难很多。

有新的体系化经验了，我们再单独分享。

记忆问题也是一样的，某种程度上记忆管理跟任务上下文管理是一回事。

LangChain 和 Claude 都提出过“晚上做梦”的设计，也就是让 Agent 在晚上激活一个对当天任务、决策、动作、交付、反馈进行审视的任务，整理记忆。

但是，具体整理什么，目前主流的做法跟两三年前的开源项目都差不多。

同样的，回头有体系化经验了再单独分享。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=000a9239&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZh4fibicv68ibSbVDKAz0icibzqvNKP3Xpj9jBSN26RgQiaznB1HR4ZJShRz17xDRxONbQg3bE8UkR1ibvrIrH1zwe7kxx1BqKZB9a630%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D9)

DeepSeek 在 SuperAgent 设计里还提到几件事，在 PersonalAgent 设计时同样值得关注借鉴：

• 全双工：工具调用改成异步，后台执行时仍能接收新消息。

• 提前行动：先在后台准备，有价值就交付，没有就丢弃。

• Watchdog：在主系统外放一个独立会话，定期检查 Worker 是否有进展、方向是否偏移。

## 总结一下

全文盘完，你会发现 Personal Agent 跟之前火了好一阵的 Harness 工程没啥区别，依然是各种传统工程实践的 Agent 应用。

强如 DeepSeek，在分享他们的 SuperAgent 设计时也在结语里写了这么一句话

回顾整套设计，我们并没有提出全新的理论，而是将计算机系统中经典的工程思想应用到了 Agent 系统的构建中。

但是，能把经典工程思想应用到 Agent 中，需要对 LLM 的特性、上下文构建、Agent 循环有透彻的理解，这是此刻“AI 产品经理”的基本功。

欢迎来我的《AI 产品经理转型实战营》线下课。我用两天时间，把这些东西背后的基本功拆开、动手做一遍。尤其是 Agent 循环、记忆和上下文工程这几块，会用能真干活的程序串起来。

我从 6 月底开始，每周末在北京·深圳·上海轮流组织。两天课程，包括：

• 大模型的基本原理、缺陷和使用边界（通过 AI 做市场调研、写 PRD、画高保真原型三个实战项目掌握）

• Workflow、RAG 和上下文工程（掌握 AI 赋能&Agent 赋能的关键能力原子化拆解）

• API 调用、Tool Use 和 Agent 循环（上手开发一个真能干活的 Agent 程序）

• MCP、Skill、CLI，以及怎样让产品对 Agent 更友好

• Vibe-Coding 实战，从想法到可运行应用（三个 AI 赋能场景，交付完整作品）

前 7 期已经在过去的 3 个月完成交付，220+ 学员全都在现场完成了至少一个 AI 产品的开发落地。

课程仍然在进行，接下来的安排如下：

| 城市 | 时间 | 状态 |
| --- | --- | --- |
| 北京-10 期 | 11 月 27-28 日 | 🟢 招募中 |
| 深圳-11 期 | 12 月 14-15 日 | 🟢 招募中 |

课程原价 3999 元，**限时早鸟价 2999 元即将结束**。

扫码添加班主任了解课程详细内容、上课方式与详细安排。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ec02196&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZhiakfmiav9UfEDdEibaKfv3QV1UGu4fQv4FZcZVmic2U3XF77OypkCKKBy4F9z3QSib5DInqNfgDvs2GxGszz2EhubHRRc7nPFx1Rg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D10)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3110a787&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTEwNjI2MA%3D%3D%26mid%3D2651935243%26idx%3D2%26sn%3De699c4d89323d1477769df99fc86271a)

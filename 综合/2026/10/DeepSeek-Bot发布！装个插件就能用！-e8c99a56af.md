---
title: "DeepSeek Bot发布！装个插件就能用！"
source: "Datawhale"
category: "综合"
score: 74
published: "2026-10-11T23:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247728499&idx=1&sn=5501ec5e0167820b1dcd66a82f1bcab8"
tags: ["DeepSeek Bot", "DSH插件", "Bot团队"]
---

# DeepSeek Bot发布！装个插件就能用！

开发者FeiZ开源基于DeepSeek Harness的DS Bot插件，支持多Bot分工、独立模型与长期记忆。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247728499&idx=1&sn=5501ec5e0167820b1dcd66a82f1bcab8)

## 内容

原创 Datawhale 2026-10-11 23:02 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=053bc64f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FzW6S9vt0cS9IYU3VNocERCZCn44Sp4JHy2EKFChPsOkEj2D0SpTFJXpic1grb7woFAnX5oJHTgGey8W3JtwAEnSpclJ0iaO4s357IhgRegUKE%2F0%3Fwx_fmt%3Djpeg)

# Datawhale干货  ******开源项目：DeepSeek-Bot******

Grok Bot之后，DeepSeek用户也能组建自己的Bot团队了。

今天凌晨，开发者FeiZ开源了DeepSeek Bot（DS Bot），一款基于DeepSeek Harness的Bot插件，连DSH负责人崔老师都点了赞。

在Harness里装上它，就能创建自己的Bot团队。每个Bot都有自己的名字和分工，可以分别选择模型，还能积累长期记忆。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8bcad1e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FzW6S9vt0cS8Oup9xKBicupScb4dVVia4demcCQ2u0IJ8rOBxQTgbFD96VicwgM3ibu8goaENk63yCbs1j7I9znpaXNu6R7UcP0acpAt1Ybnn65s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

```
开源地址：https://github.com/FeiZhuLulu/DeepSeek-Bot
```

作者的演示里，用户向主管Chief说明了想要的团队分工，Chief就创建了写手Bot和程序员Bot，再把它们拉进同一个群。

可以给每个Bot分别设置名字、职责和模型，它们也能保存长期记忆。一个负责写稿，一个负责写代码，需要合作时再到群里讨论。

团队建好后，Chief还能接着分配任务，协调群里的工作。

## 一、主管带队，Bot各有分工

演示里的Chief，就是DS Bot的主管Bot（Main Bot）。创建其他Bot、修改配置、管理群聊，都可以交给它。Bot一多，逐个改配置就有点费事，作者也建议直接通过对话完成配置，告诉主管需要哪些成员、各自负责什么就行。

团队里的每个Bot，都可以分别设置名字、职责、指令和模型。后续还能继续和同一个Bot对话，接着处理之前的任务。

Main Bot管理整个团队，群聊管理员负责当前群的成员和设置。同一个Bot可以身兼两职，Chief就能一边管团队，一边协调群里的工作。

群里收到新消息，默认先由管理员回复，再按需要调用其他Bot。想单独找哪个成员，直接@它就行。

项目的群聊演示里，写手先给出博客的题目和提纲，Chief再让程序员补充建站方案。写手还在群里询问部署方式，程序员随后给出了技术栈和上线步骤。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bb0d025&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FzW6S9vt0cS94vUJu8eBI685KBPYLSepVgsxpzWoM8mhEYLuegvXQEZTfIfR904SywLZricNszIXp3aTicJB0hVNaYYOAdO0L6gUDZ0FR27iaD0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

多一个Bot参与、多讨论几轮，都可能增加Token消耗。先由管理员回复，再调用需要的Bot，就是为了避免每个成员都回复一遍。

# 二、重要信息，留到下次对话

长期用一个Bot，反复交代同一件事，多少有点烦。DS Bot可以保存个人偏好、已经做出的决定等信息。下次聊到相关话题时，Bot可以参考这些记忆，不用每次都从头交代。

每个Bot都有自己的记忆，团队还有一份共享记忆。需要让其他Bot知道的信息，可以存到共享记忆中。这两种记忆都用Markdown文件保存。

记忆审查默认开启。每轮对话结束后，模型会检查用户发来的新信息，判断哪些内容需要记下来，以及已有记忆是否需要更新或删除。记忆可以在Bot详情页查看和修改，也可以通过对话管理，让Bot记住或忘掉某条信息。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1434470&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FzW6S9vt0cSib3okoQzk5EP1ClFwU3BUaJiabVsttBtgIh26zgStjicHMhnA9ODsTeuKRVtXzRibgPBnx8nicCuclazuIbibhia9pbwcYAH78Kic1UD4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对话太长，接近模型的上下文窗口上限时，DS Bot会根据任务进展决定如何继续。它可以整理摘要、压缩上下文，也可以生成交接摘要，在新的会话中接着处理任务。界面上仍然是一段连续对话，早期记录保存在本地，需要时可以搜索。

记忆里放的是以后还要用的信息，历史记录留着之前聊过的细节。想核对某次讨论，可以让Bot回头查记录。

团队设置、聊天记录和记忆都保存在本地，默认放在DSH主目录~/.dsh下的bot/和sessions/文件夹里。卸载插件不会自动删除这些数据。

# 三、一支Bot团队，可以搭配不同模型

写手和程序员的分工不同，使用的模型也可以分别选择。DS Bot用的是Harness里已经配置好、能够正常调用的模型。

模型也能在详情页里随时切换。不过，作者建议每个Bot尽量长期使用同一个模型，确实需要时再换。

Bot运行时，会消耗所接入模型的额度。在“设置”的“用量”页面，可以按时间、Bot和模型查看Token统计，了解每个Bot用了多少Token。页面只统计Token数量，不会换算成费用。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c4b7040&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FzW6S9vt0cSibTZrclRAqRA5CqWL1Wf2c9jaVCGkvQhGDwLS6biby9tDXmEhcSSp7TEn8JB8TpFDFnUicCHgwsT6CFveYPBtAJ6NjKpBmsMEGOI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

# 写在最后：桌面端和Web端，装个插件就能用

DS Bot是Harness的插件。安装前，需要先装好Harness，并配置至少一个可用模型。

macOS和Windows用户可以直接用桌面端，安装插件就这几步。

1. 在侧边栏打开“插件”，点击“添加插件”。

2. 在“包名或地址”中填写ds-bot。中国大陆用户可选择“中国大陆镜像源”。

3. 点击“安装”，再选择“立即启用”。如果提示下次启动生效，完全退出Harness后重新打开。

装好后，为Chief选一个模型，再告诉它需要哪些Bot、各自负责什么。创建Bot和配置群聊，都可以通过对话完成。

Web端也能用。准备好Node.js 22.19或更高版本，以及pnpm，再按项目给出的命令安装和启动。

```
npx @deepseek-ai/dsh@0.2.1-alpha.1 plugin --profile web add ds-bot  
npx @deepseek-ai/dsh@0.2.1-alpha.1 web
```

目前，DS Bot 还处于早期阶段，一起体验起来！

![图片](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247728499&idx=1&sn=5501ec5e0167820b1dcd66a82f1bcab8)**一起“**点****赞”****三连**↓**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=457f0268&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIyNjM2MzQyNg%3D%3D%26mid%3D2247728499%26idx%3D1%26sn%3D5501ec5e0167820b1dcd66a82f1bcab8)

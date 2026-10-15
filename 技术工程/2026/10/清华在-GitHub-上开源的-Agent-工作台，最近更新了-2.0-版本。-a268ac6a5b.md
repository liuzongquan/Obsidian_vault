---
title: "清华在 GitHub 上开源的 Agent 工作台，最近更新了 2.0 版本。"
source: "逛逛GitHub"
category: "技术工程"
score: 72
published: "2026-10-15T14:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537716&idx=1&sn=b88d7aec28cf8cc8bbb217813d392f91"
tags: ["PilotDeck 2.0", "清华THUNLP", "Agent工作台"]
---

# 清华在 GitHub 上开源的 Agent 工作台，最近更新了 2.0 版本。

清华THUNLP与面壁智能等联合开源Agent工作台PilotDeck发布2.0，强化办公文件处理、智能路由与持续任务执行。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247537716&idx=1&sn=b88d7aec28cf8cc8bbb217813d392f91)

## 内容

原创 逛逛 2026-10-15 14:03 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=167bd015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU34f4F3pGcw9CarIYlPdCYYEugmdjXWOtJpExo0AjFbLaOkVdQRDZlmbfCyapIHFwWicqxzeHFyqXh7suDVIHznEKkQv0jZBQTw%2F0%3Fwx_fmt%3Djpeg)

逛 GitHub 的时候，看到了一个叫 PilotDeck 的开源项目，Harness 领域的开源小钢炮。

它是由清华大学 THUNLP、面壁智能、OpenBMB 和 AI9Stars 联合开发的开源 AI Agent 工作台。

这个开源项目虽然也是一个 Agent 工作台。

但是和 Codex、Workbuddy 啥的还是有一些差异。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ec7d40c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0VfBflqUPXDfHUZiahjhUlvmmpaI4V7gt9c9PqGiaGPTJ9KBxEBicOEuLCia9QSQV4QpOJAaOrS4XJoNemZ7db6SqGjkj0ictxrUia0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个 Agent 是面向任务的。这个开源项目大概有如下几个亮点：

* 开源透明：代码公开，支持自行部署和修改，运行逻辑有据可查。
* 项目级隔离：每个项目都有自己的文件、记忆和工具，不会互相混乱。
* 记忆白盒化：AI 的记忆看得见、改得了，出错也能一键恢复。
* 模型智能路由：简单问题用轻量模型，复杂任务用强力模型，更省钱也更高效。
* 一直在线执行：即使你不在线，Agent 也能在后台持续处理任务并交付结果。
* 不绑定任何大厂：支持多家模型和本地模型，按需选择，自由切换。

这次 PilotDeck 2.0 的更新，重点放在了日常办公上：

* 处理办公文件：优化 Word、Excel、PPT 等文件的处理流程，从读取材料到生成、修改和检查成果。
* 持续执行复杂任务：改善网络波动、输出过长、上下文增长时的任务执行，减少从头重跑。
* 按任务搭配模型：通过智能路由，把不同工作分给合适的模型，控制调用费用。
* 上手和追改更方便：重新设计首次配置，优化文件上传、成果预览和对话中的任务调整。

**01

**开源项目简介****

PilotDeck 以工作区（WorkSpace），来组织任务。每个工作区都有自己的文件、记忆和技能。

你可以把一个项目需要的文件、对话和执行过程放在同一个空间里，Agent 在这个空间中读取材料、处理任务并保存成果。

和普通聊天窗口相比，工作区更适合持续几轮甚至更久的工作。

比如先让它根据资料整理一份报告，检查后再补充数据，最后按照同事意见调整章节。

每一步都围绕同一组项目材料继续，不必每次从头交代背景。

比如可以在本地一个文件夹放上公司的销售流水、客户数据、成本分析报告相关的数据。后续围绕公司相关分析任务都在这个工作区进行。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ff6f7c6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1gpLAcaMrek4K7fwn99icz2CqdLmjXGuVF6c42OWty8LVpKkRYNFynxGvv2nfPLoOmPvZPgoDTq8jNTsQoDTNJpBGvchEibWlw8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PilotDeck 2.0 优化了内置的办公 Skills，包括 PPT、Word、Excel 等等。

Word Skill 还支持批注、修订和页面检查。Excel Skill 更关注数据、公式和计算结果。

PPT Skill 覆盖内容和视觉编辑，也会通过结构检查、前后对比、逐页渲染来核对成果。

最终生成一份可以编辑的 PPT。

比如根据销售流水、客户数据和成本分析 PDF 报告，生成一份月度经营数据汇报 PPT。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=002eca2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1bgibKwPicfu4lPMV45tktGUy2crvYic5Bn75huzmTf7xib4n7Nh3ATcnlricUCrCG6YmfzX3tA98keqKia4Rr0jjqjYbticbGrvfMp8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6d11b3ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU0dHeicSy79I75d4oJic24gqp1dKXaLRFb48IOdmoG2dSOm21T707ZPNVWSoxxgF5NBEKVd6He9M43M1DmUUIm5zGvUgic3aERkA4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5995f5f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU2XDmcMJCRWYANCVqfEzsn85oicMuUnbUMjGfht3RPY9bPYrLx4axicfk0DIpT4cfib1sbbCx6hdYPEic1F863MBkb4gQMeL3dYibKw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

后续和公司运营相关的材料都可以往里面丢，持续的在这个工作区去对话，持续的聊就行了。

这个工作区有自己独立的文件、记忆与技能。多任务并行互不干扰，而且技能还能随任务自动沉淀，

没有全局的上下文污染。

记忆白盒化

多项目并行时，记忆可以做到白盒可追溯。

比如 AI 记错了，能够定位到哪条记忆出错了，直接改就行了，不需要重开会话。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3462cec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1RuOPfvmL673wWy1w60ibUvEARzxKss0hGbVsK2BVKB3WrP6IftZrxnML6DLzic8yBqeCZFicFQiavc0fQL9ZficFP1mY39Dic6MTA4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

记忆的生成、抽取、存储与使用全链路都能看到的。

还内置 Dream 模式，利用空闲时间自动归纳整理。

智能路由，让模型分工处理任务 

PilotDeck 的智能路由会为任务搭配模型。 

主模型负责规划，再把适合拆出的工作交给其他模型执行。 

比如让 PilotDeck 做小红书运营。整体规划和文本润色就可以由不同模型分工处理，能更性价比的这个任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2cae745c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU3Jc95vCibibuq0OyYBccTxoZvWBicOTF9gt5Awjf0Mw2KwaCzdShadhx1sEexric4ibtpDiaSoMibIPp3ujltdmkO4HSVruAWvMFIs8U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

主、子模型全部使用一样的模型要比开启智能路由费用高 4 倍多。

开源项目也做了另外一个测试，多语言播客分发、多源数据报告等 7 项复杂任务的测试，也给出了模型组合与单模型的对照：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=14e7157c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2Mqh8qfbtNZlmiaJeOpAibNibbuz37bBqPXWc35MT0UmS83ctYPezjTztjic61CTdCEL7IPBiaUNeUAPy4JvwCA2Ekm46AiaIolUouY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**02

**安装与开始使用****

你可以从 PilotDeck 官网或者 GitHub 的 Release 页面下载桌面安装包，也可以使用一键安装脚本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f32a2d1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU13D8NMXS5MV7YVL6joib3zwdGqIDr8IKXibMgZzG5CKFBOnqyqzYS9ibpZoia26JEUQ0iaqPl8jJftjAfwmUHJicxTPVD6hYlthG0kg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

也可以通过下面的一键安装命令进行安装。

如果你是 macOS 或 Linux 的设备，用下面这个安装命令：

```
curl -fsSL https://raw.githubusercontent.com/OpenBMB/PilotDeck/main/install.sh | bash
```

脚本会自动检查 Node.js 22、下载代码、安装依赖并构建前端。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15efc824&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3j0vv0HJQUOh2zcibBaIn94RHYQREciaQJ1hQrO1F4joaZNWBByDbrvQAWH8chuAbMn0DzQmSh1ibibPmvic7wISOH5MptwSW4MxTI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

完成后输入 `pilotdeck` 启动。

再在浏览器打开 `http://localhost:3001 就行了。`

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=089ba619&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU31vB8M3A1niawqWvDkic0MetpbqAIsIPOvVKXibfIx3vaJVBUYHXTU1ow7A51ufKib3mJv05gEK2xk4xstLnVc5exklLPdwWJibnXg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

首次打开网页后，按引导选择大模型服务商并填入 API Key 和模型即可开始使用，配置会保存到本机。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bc714039&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0cUd7ek8ahjq9JNW7MuRh33FpjsZ9GjOS9cJicHwMB211ciblpeduibFz6EhN7RG9muibgCxUvHk8V02csbjOOiaH8DBzhPoNZ8tnI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=175c1003&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU0U1Lhjen9tAtaDSvRFGyMs4VJGUnp3NiaMiccbx5HVB8EwzKribCiagHQ7mf8k2iag33gF4IHHiaSLSiclFictD5rgllp3NsLCCgPcCyc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=02310e71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0odHOicJQiaQVsu2Wyc93JYHPg4l0syGZ6NLIZVgBSFD4quBCIPVKxOhiaxIfpzor2n1OcHJNppO4IsBbDX6w0IPO4cTxH3sL1M4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aebcc7bf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU2X2slA9fwpiaLbzYXx3rDr9Ial3COiaQNGZoG8jcFF5TZGpe2zrLBPTDk68RATkyhOdJYHrfP5WDoKFCgFAFdRWW49flu52F7qE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如果是 Windows ，用 PowerShell 的安装命令：

```
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/OpenBMB/PilotDeck/main/install.ps1 | iex"
```

安装完成后，将终端显示的地址复制到浏览器打开。

通常也是 `http://localhost:3001`

如果之后要再次启动，在新的 PowerShell 窗口运行 `pilotdeck` 即可。

开也可以选择克隆源码后用 `pnpm` 启动，或在已安装 Docker 的环境中运行 `docker compose up -d --build` 进行容器部署。

```
开源地址：https://github.com/OpenBMB/PilotDeck/blob/main/README.zh.md  
官网：https://pilotdeck.openbmb.cn/
```

03

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=17dcb321&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247537716%26idx%3D1%26sn%3Db88d7aec28cf8cc8bbb217813d392f91)

---
title: "花10小时改造一台“老电视”！因懒得下沙发，程序员让Claude写代码：看剧、打游戏全靠一个遥控器"
source: "CSDN"
category: "人工智能"
score: 62
published: "2026-11-25T17:34:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839027&idx=1&sn=1a8bcb5c448351e425fe0dd980fb59e2"
tags: ["Claude写代码", "ESP32", "红外遥控"]
---

# 花10小时改造一台“老电视”！因懒得下沙发，程序员让Claude写代码：看剧、打游戏全靠一个遥控器

开发者Quentin Santos用ESP32和红外模块改造老电视，借助Claude写代码实现遥控器控制电脑播放。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839027&idx=1&sn=1a8bcb5c448351e425fe0dd980fb59e2)

## 内容

CSDN 2026-11-25 17:34 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cd63b9a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEyiarRnSacLxUuialW4BGYlic3QldIAgGZScdhQkVicS6WcVJ8dHVMTIZYp86VUthaia3OO2F4BCp8ZvNrehWWM2G5AM5ZbZBOdsib5k%2F0%3Fwx_fmt%3Djpeg)

一场从「不想起身」开始的 DIY 项目就此展开，这一次他还拉来了 Claude 当帮手。

整理 | 郑丽媛

出品 | CSDN（ID：CSDNnews）

提问：程序员到底能有多“懒”？有人为了少敲几行代码写脚本，有人为了少点几下鼠标开发自动化工具，还有人，竟然为了不从沙发上起来，花了整整 10 个小时改造一台老电视！

事情的起因其实很简单：Quentin Santos 家里有一台便宜的老电视，没有 Wi-Fi、也没有智能电视那些复杂功能，但它可以通过 HDMI 连接到他的台式电脑，平时看电影、追剧倒也够用。

唯一的问题是，每次想看点东西，他都得先从沙发上爬起来，走到电脑前，打开第二块显示器，启动播放器，把窗口拖到电视所在的屏幕，再切换全屏。等他终于回到沙发，又发现无线键盘忘在了电脑桌上……于是，他只能再起来一趟。

这套操作终于让 Santos 忍无可忍。他猛然想起一条经典准则：程序员最重要的“美德”之一，就是懒惰（Laziness）——既然电视有遥控器，为什么不能直接用遥控器控制电脑？

于是，一场从「不想起身」开始的 DIY 项目就此展开，这一次他还拉来了 Claude 当帮手。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

不想再跑腿，他给老电视接上了 ESP32

先简单介绍一下 Quentin Santos：从小学时就开始接触编程，如今主要用 Rust 开发，还拥有里昂高等师范学院（ENS de Lyon）的计算机科学硕士学位，以及巴黎高等师范学院（ENS）的密码学博士学位。

Santos 家里有一台非常普通的老电视，价格便宜，没有网络连接，也没有如今智能电视上那些复杂的功能。不过，它有一个很实用的特点：可以通过 HDMI 连接到他的台式电脑。

这样一来，他就能坐在沙发上，用电视看电影和电视剧——问题在于，每次想切换内容，都必须先到电脑前手动操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1cb25e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzHDxFIfFxdVpXyBDmZxGic8uVYCUIp956n47RXG1PQ23lbKZozkFIfibKkBsHMtZaox0NpHVMF55gpmSgjxWvtUjmGnmPznZGFk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对于一名奉行「能坐着绝不站着」原则的程序员来说，Santos 显然无法接受。于是，他先买来一套红外发射器和接收器，又从抽屉里翻出了 ESP32-C3 Mini 开发板、一块迷你面包板和几根杜邦线，搭建了一个简易的红外控制设备。

简单介绍一下：ESP32-C3 是乐鑫（Espressif）推出的一款微控制器，集成了 Wi-Fi 和蓝牙低功耗通信能力。借助 Wi-Fi，它可以连接家庭网络，与电脑进行通信，再通过红外模块收发遥控信号。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f74a3135&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEzKTVf3N8MHiancjKRnJvdJlKwDYac5VcibCg5LoLnx0icHiapgHwSFzOrrCGicKbgyYJWciboyqhkaYibbsqHsHOCnbUnLeQib31icAxTs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

接下来的工作，则交给了 Claude。Santos 之前就有用乐鑫微控制器开发项目的经验，但这次他坦言，Claude 在编写相关代码方面确实比自己快得多。

借助 Claude Opus 5.5，他识别出了电视遥控器各个按键对应的 RC-5 红外编码，并编写了几段控制脚本。RC-5 是一种常见的红外遥控通信协议，电视遥控器按下不同按键时，会发送对应的编码ESP32 接收到信号后，就能判断用户究竟按下了哪个按钮，再通过 Wi-Fi 通知电脑执行相应操作。

最终，原本需要手动完成的整套流程，被压缩成了一个简单动作：按下遥控器上的一个按键，电脑就会自动打开第二块显示器、启动指定应用，并将窗口切换到全屏。

最初的目标达成了，但对 Santos 而言，这只是整个项目的开始。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

四个彩色按键，塞进了影音、游戏和壁炉

解决了看电影的问题后，Santos 很快又有了新想法。

他家里还收藏着不少老游戏主机，可每次想玩游戏，都要重新连接各种设备，整理一堆线缆，过程相当麻烦——反正电脑已经连接电视了，不如直接在电脑上运行游戏模拟器？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aec3f057&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEypd3NHzaiaPyj4hsgmzHUt9qsWibaIia2fcUp5rUTicOaXgFN57pZXCgYoh8bxHdDQj0uibnf3v1Z1sRn2YwfTtBuia7GgFkW38HLkM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

于是，他陆续安装了 DuckStation、PCSX2、Dolphin、Cemu 等模拟器，分别用于运行 PlayStation、PlayStation 2、GameCube、Wii 和 Wii U 等平台的游戏。他还安装了 ES-DE（EmulationStation Desktop Edition）作为统一的游戏前端，用来整合和管理不同模拟器。

接下来，Santos 为这些模拟器配置了两只 Xbox 手柄，并让 Claude 编写启动脚本。现在，只要按下电视遥控器上的指定按键，电脑就能自动进入相应的游戏环境。

但问题又来了：电视遥控器上有四个彩色按键，他目前只用掉了两个。对于一个已经开始折腾的人来说，空着的按键显然不能浪费。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f244ae10&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEwGdUlEzYhvwGVT7ju9qcPIqqReXZfc0QSd4OmcAK6X85iaXKbyjfJGdM6FTUN0ZjnAmr3rXicgXDRjBU0VkibDvws9IrKEZgkRnA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

于是，Claude 又帮他增加了两种模式：

●一种是“壁炉模式”（Fireplace Mode）。顾名思义，就是播放一些长达 10 小时的视频，其中最重要的内容当然是壁炉里燃烧的火焰。想象一下，窝在沙发上，电视里播放着噼啪作响的壁炉画面，倒也挺有氛围。

●另一种则是 Steam 的 Big Picture 模式，这是 Steam 专门针对电视大屏和手柄操作设计的界面，可以直接把电脑变成一台客厅游戏机。

至此，四个彩色按键终于全部安排妥当：看剧、玩游戏模拟器、看壁炉，以及启动 Steam。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

窗口总跑错屏幕，他干脆把电脑拆成两个桌面

不过，随着功能越来越多，新的麻烦也出现了。由于电脑同时连接了显示器和电视，有时候程序窗口会跑错地方：明明想在电视上启动游戏，结果游戏窗口却出现在电脑显示器上。

为此，Santos 决定换一种更彻底的方案：从原本的双屏桌面切换到 Multiseat（多座）配置。

简单来说，之前的方案是让一个桌面环境横跨两块屏幕，而 Multiseat 则是让两块屏幕分别运行独立的 X 会话，相当于在一台电脑上建立两个相互独立的桌面环境。这样一来，他可以在电脑显示器上正常工作，同时让电视独立运行影音或游戏程序，两个屏幕互不干扰。

但这也带来了一个新问题：电视现在拥有独立的桌面会话，他无法再从自己日常使用的桌面环境中直接控制电视上的窗口——怎么办？继续找 Claude 吧。

这一次，Santos 让 Claude 帮忙开发了一个管理面板，把整个系统的控制功能集中到了一起。

这个面板不仅提供了一个虚拟电视遥控器，还能直接通过 ESP32 设备发送红外信号。与此同时，ESP32 还会追踪真实遥控器发出的音量变化，让虚拟面板和实体遥控器保持同步。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb5407c5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEwiclGyllXBE5LuOFXH51waJ8QEVl1eKxzd6d1tWnkQzlibiasEibBRUQhc4cfSCyx9ZnGScpoeKntJicHicmQUhWybxd4OgW9qAI5Bg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

除此之外，管理面板还集成了多项功能：

●远程控制电脑： 可以直接向电脑发送命令，启动或切换不同应用。

●虚拟游戏手柄： 不需要拿起实体手柄，也能通过面板进行操作。

●实时画面串流： 可以直接查看电视当前显示的内容，甚至支持鼠标点击。

还有一个很贴心的自动化设计：当他打开一只 Xbox 手柄时，系统会自动切换到游戏模拟器或 Steam 模式；当最后一只手柄关闭时，又会自动返回壁炉模式。

至此，从遥控器到电脑再到电视屏幕，整个控制链终于打通了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

花了 10 小时，Claude 也不是每次都靠谱

根据 Santos 的说法，整个项目从头到尾大约花费了 10 个小时，其中大部分时间都用在了游戏模拟器的安装和配置上。此外，他还专门花了不少时间优化系统响应速度：毕竟，他折腾这一切是为了“偷懒”，要是按下遥控器后还要等半天才能响应，那就没意义了。

而整个过程中， Claude 也没有完全接管 Santos 的开发工作。

Santos 坦言，目前的 Claude 还是需要受到严格监督：有时会把开发方向带偏，有时会留下明显的 Bug，还有时会提出一些看似合理、实际上没有解决根本问题的修复方案。但他也肯定了 Claude 带来的效率提升：如果没有 AI 帮忙，最初那个简单的遥控器控制功能可能就会让他花上不少时间，后面他也未必会有动力继续扩展到游戏模拟器、远程管理面板等功能。

或许，这正是 AI 编程工具最有意思的价值：它不一定能替开发者完成所有事情，却能大幅降低一个想法从「算了，太麻烦」到「不如真的做出来」之间的门槛。

最后在你看来，你觉得 Santos 的这趟折腾值不值得呢？

参考链接：<https://qsantos.fr/2026/11/19/making-a-dumb-tv-just-smart-enough/>

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1b07dfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QMEd7JV6oohKJ9SgkGkTiaBZrGggH6QSVG8H5WfZpfYbcGVO12h6PPfQ%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D23)

# [“3年，用户数超过macOS？”Rails之父DHH直言：Windows、macOS压根不适合Agent时代！指望几百万行源代码构成护城河？简直是在做梦](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838955&idx=1&sn=569fdf364b112b44a8a1236aedf6d331&scene=21#wechat_redirect)

# [从万卡训推、超节点到开源算子：华为云与昇腾拆解万亿模型全栈底座](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838939&idx=1&sn=074c21f843fa7ce4fb4e689f45c0ba0d&scene=21#wechat_redirect)

# [软件退居幕后，智能体大爆发：谁来建设下一代应用商店？](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247838909&idx=1&sn=78c8520d7b8de643b860090259bf4479&scene=21#wechat_redirect)

加入 CSDN 读者俱乐部 · AI Dspace

这里汇聚关注 AI 技术与产业发展的开发者、技术爱好者和行业实践者，一起交流大模型、Agent、AI Coding、AI Infra 等热门话题，分享技术干货、前沿洞察与真实实践。

还可以第一时间获取 CSDN 精选内容、技术活动及专属社群福利。

扫码加入 AI Dspace，和更多同行者一起探索 AI 的无限可能！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=916ae230&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEx6MWxuFC11CgoqfjZqvyKK74xddhY2FB4JanZCrJEcvDsGhVC6tw4cD8rheibagSiawT599vSiayD0Cpjia2pDdXHzQia86tLpU2RU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8a624b42&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839027%26idx%3D1%26sn%3D1a8bcb5c448351e425fe0dd980fb59e2)

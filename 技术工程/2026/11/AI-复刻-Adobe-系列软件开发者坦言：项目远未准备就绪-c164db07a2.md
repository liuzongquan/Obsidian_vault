---
title: "AI 复刻 Adobe 系列软件开发者坦言：项目远未准备就绪"
source: "InfoQ 中文"
category: "技术工程"
score: 75
published: "2026-11-05T16:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296621&idx=3&sn=0b6a7e23cae5a13d007f8c9c9bab280a"
tags: ["Claude Opus 5.5", "Adobe开源替代", "可用度45%"]
---

# AI 复刻 Adobe 系列软件开发者坦言：项目远未准备就绪

开发者用Claude Opus 5.5生成7款Adobe开源替代工具，实测正式工作可用度约45%，完全对标还需2300至4100智能体工时。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296621&idx=3&sn=0b6a7e23cae5a13d007f8c9c9bab280a)

## 内容

InfoQ 2026-11-05 16:33 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e6fb42a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNhByz6iaO2tjauB2ZTKRvSUAAyPibgPTibKOXMuP03ia9ktNzIveicvxueLIHdMvLMGMfOTnHadR4LJSAC6Ks23ibrBlYrXem2YicyYL4%2F0%3Fwx_fmt%3Djpeg)

开发者用 Claude Opus 5.5 开发 7 款 Adobe 开源替代工具，项目实际可用度仅 45%，完全对标原版还需 2300 至 4100 小时 AI 智能体工时。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Steef-Jan Wiggers

译者 ｜ 明知山

Brandon Thomas 把他用 AI 构建的七款 Adobe 应用 开源替代项目 发到了 Hacker News 上，但立刻又给它泼了冷水。“我还没准备好把这个发到 HN 上，”他写道，“离可读还差得很远。”他表示等项目结束 Beta 测试阶段后会再发一次。

几天前，五个 Reddit 子版块都发布了 预告帖，传递的信息却截然不同，称项目即将进入 Beta 阶段，有望在一个月内实现近乎 100% 的功能对齐。而代码库的说明与 Hacker News 上的说法一致。

Thomas 借助 Claude Opus 5.5 用 Rust 语言构建了这些应用，并为浏览器提供了 WebAssembly 构建版本，对标 Photoshop、Illustrator、Premiere、Lightroom、After Effects、InDesign 和 Acrobat Pro。所有代码均以 MIT 和 Apache 许可发布。

PhotoCraft 的 ROADMAP.md（更新于 10 月 11 日）显示，功能覆盖度约为 76%，具体为：628 个菜单已全部完成（628/628）、68 个工具完成 56 个、35 个面板完成 30 个、31 种格式完成 13 种加 4 种待完善。另一组评估数据：面向正式工作的可用度约 45%；专业使用者体验得分 43%；只使用核心功能的用户体验得分 61%。距离 Beta 阶段还需 1100 到 1800 小时，达到功能完全对等还需 2300 到 4100 小时——按一个智能体顺序工作的 Claude Opus 5.5 实际耗时计算。目标被精确锁定为：Photoshop 2026，版本 27.11.0，以 10 月 10 日本地安装的原版程序作为参照基准。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=09f9bb8c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FhLLZnAbUwNgdg6AKhXDBFZmP7Pyo9HiccCCSygcprEWhmHkuxQ3NUqHiaL6iaCzVWAD57KMFSCJEAFBU6RNGIOw1v2Q4wlzmIOlzwZNG5rTibico%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

PhotoCraft 截图：这款开源版 Photoshop 替代品正在编辑一幅葛饰北斋版画，层面板里可见调整图层、文字图层与形状图层。（来源：GitHub）

路线图中对项目为何仍处于 Alpha 阶段的自我剖析，比外界批评还要严苛。0.5 和 0.6 版本的用户已提交 579 个未解决的问题，25 项性能指标中有 22 项未达标，而且“我们生成的 PSD 文件尚无法被 Photoshop 稳定正常打开”。对于一款旨在取代 Photoshop 的软件来说，文件互通性可不是可以忽略的小问题。

但项目体量是实打实的，首次提交于 9 月 30 日，最新提交为 10 月 13 日。短短 14 天内，代码库累计有 2152 次代码提交、1004 个合并的 PR，1306 个文件，合计 539017 行 Rust 代码。Git 记录里有 317 个不同贡献者身份，因此“独立开发者”的说法几乎从一开始就不成立了。Claude 作为提交作者出现了 277 次。

安装过这些应用的用户，反馈分化情况和路线图的评估一致。Reddit 用户 Painted-Arcana 直接对这款 Photoshop 复刻版提出批评：

> 很糟糕。你甚至不能通过按 Alt 键来使用吸管工具。除了几个静态预设之外，你根本无法修改布局。我还能列出一堆问题，但只用了 2 分钟就很清楚，它根本没法替代 Photoshop。

摄影师们主要吐槽 RAW 处理流程。用户 Sea-Temporary-6995 反馈，打开索尼 a7c 的文件提亮阴影时会出现噪点和色带；用户 OspreyChaser 表示多款尼康机型的 RAW 文件无法识别。最简单的一款应用则表现最好：Hacker News 用户 Krasnol 反馈 PDFCraft 运行无缺陷。

大部分报道很少提到代码库里写了多少开发规范。AGENTS.md 里有一条净室规则：团队“仅研究 Photoshop 及其他专有编辑器的行为和外观”，不复制代码、着色器、配置文件或资源，而是“基于公开规范（Adobe PSD 规范、ICC、ISO 32000 混合模式、论文）和实际的观察”来实现。每个变更都要通过测试，`panic_hunt` 模糊测试会用异常参数遍历所有命令；格式兼容性会用一套 Photoshop 原生生成的 PSD 测试集 来校验。这些应用还公开了一个 JSON 控制通道和一个 MCP 服务器，这样编码智能体就能驱动正在运行的应用并截图，以便自检界面效果。

正是这种开发方式引发了争议。用户 kmeisthax 直言：“根本不存在什么洁净室式的 Vibe Coding。”洁净室开发规范要求有两个完全隔离的团队：一个负责撰写规范，另一个在看不到原版代码的前提下实现功能。

最公允的评价来自另一个做同类项目的开发者。用户 az\_liberal\_geek 正在开发 Hew，用 Claude 打造开源版 SketchUp 替代品：

> Hew 的第一个版本出来得很快，观感和基础功能都很不错，但 Bug 也很多，会以意想不到的方式失败。添加一个大功能需要先写提示词，再加上几个小时的 Claude 开发时间，然后我自己再花更多时间进行测试和打磨。

他认为达到功能对等需要一年时间，而不是一个月。这个代码库自身的预估时间也接近这个区间。

Thomas 之后也调整了对外说法，他在 Hacker News 上表示：“实现 99% 功能对齐还需要一段时间，但我确信是以月为单位，而不是以年。”

查看英文原文：

<https://www.infoq.com/news/2026/10/photocraft-adobe-parity/>

声明：本文为 InfoQ 翻译，不代表平台观点，也不构成投资建议，未经许可禁止转载。

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[混元 Hy4 实测：腾讯的产品基因，模型继承了几分？](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296553&idx=1&sn=54f5c4d943684ef26baa21e86ee2d6eb&scene=21#wechat_redirect)

[Linux内核也能造了？Codex 11天写出13.9万行新内核，Rocky Linux 10跑起来了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296447&idx=1&sn=8b232daf43bc7f14d96e6104a4a62ea2&scene=21#wechat_redirect)

[从写一行代码到帮一家企业运转：腾讯 Agent 这一年的“野心”与边界](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296425&idx=1&sn=9fed3d19532e81b3c72c6e30c6449210&scene=21#wechat_redirect)

[框架选不对，Claude 开发成本多一倍：前端十年框架膨胀，终于有人买单了](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296366&idx=1&sn=595518dd8509ab628a36b7c4701e1578&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=72a54bbc&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651296621%26idx%3D3%26sn%3D0b6a7e23cae5a13d007f8c9c9bab280a)

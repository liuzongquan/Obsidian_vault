---
title: "做了15年PHP框架，Laravel用两个月推出Rust版，性能暴涨18倍！创始人发问：2027年还有多少新项目会选择PHP？"
source: "CSDN"
category: "综合"
score: 70
published: "2026-12-02T16:39:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839348&idx=2&sn=cc4d9d0400a82c2581a497ba1a868ee7"
tags: ["Laravel Rust", "Taylor Otwell", "性能18倍"]
---

# 做了15年PHP框架，Laravel用两个月推出Rust版，性能暴涨18倍！创始人发问：2027年还有多少新项目会选择PHP？

Laravel推出基于Rust的全栈异步框架首个Beta，峰值吞吐为PHP版18倍，创始人担忧PHP未来。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839348&idx=2&sn=cc4d9d0400a82c2581a497ba1a868ee7)

## 内容

CSDN 2026-12-02 16:39 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03daade9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FS1iaf4GgGjExqiaaicz7ZFYvJtuLZK8VwQEf4zPnczjHicGtyDampJe2GqZxibEsmhNLQGZaBrljlFx8UanSO9kJd7QN41SLo9YfONrAXZXqgVUI%2F0%3Fwx_fmt%3Djpeg)

一个在 PHP 生态深耕了 15 年的框架，突然决定拥抱 Rust 了。

整理 | 屠敏

出品 | CSDN（ID：CSDNnews）

一个在 PHP 生态深耕了 15 年的框架，突然决定拥抱 Rust 了。

当地时间 12 月 1 日，知名 PHP Web 应用框架 Laravel 创始人 Taylor Otwell 接连发文，正式宣布推出基于 Rust 语言构建的全栈异步 Web 开发框架——Laravel Rust。目前该框架采用 MIT 许可，已经发布了首个 Beta 版本。

据官方公布的测试数据显示，新框架峰值吞吐量达到每秒 1774 个请求，是 Laravel PHP 的 18 倍左右。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c9efd3a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzAD7k6PBACgRvr1LrCjhJTRC0xSqGFtlRAoBQ3s53JLYdC5tH7TQsWjvQIhrDxMfprV5RLzSSqjUiatFGfV2fSdAwPn55zttOE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

与此同时，吸引众人注意的还有一封来自 Taylor Otwell 的公开信。

他在信中坦言，自己一直在思考一个问题：

「2027 年及以后，还有多少雄心勃勃的新项目会选择 PHP？」

一个亲手打造 Laravel、在 PHP 生态深耕 15 年的开发者，为什么突然开始担心 PHP 的未来？这次推出 Rust 版本，又究竟是为了性能，还是为了应对 AI 带来的软件开发方式变化？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

AI 改变软件开发，Laravel 创始人自曝陷入难题

在公开信《A letter to the Laravel community》中，Taylor Otwell 首先回顾了自己与 Laravel 一起走过的 15 年。

于他而言，Laravel 不只是一套代码。

过去这些年，有开发者通过 Laravel 改变职业生涯、养家糊口，也有人从零开始创办公司。围绕这个框架形成的友谊、合作关系，以及每年 Laracon 大会上开发者们的交流，才是他最珍视的部分。

他在信中写道：「回顾这 15 年，代码并不是我最珍视的部分。一直以来，最有价值的都是你们，是这个社区。」

但过去一年，AI 开始改变软件开发方式，他发现自己逐渐陷入一个难题。

Laravel 最初诞生的目的，是让开发者能够更加愉快、自然地手写代码。但当人们越来越少亲自编写和阅读大规模应用代码时，这套围绕人类开发体验建立起来的框架，还能发挥多大价值？以及 PHP 又该何去何从？

随后，他坦言道，「如果我们坦诚一点，社区里的大多数人可能都想过：2027 年及以后，还有多少雄心勃勃的新项目会选择 PHP？这对我的职业生涯意味着什么？」

Taylor Otwell 的这番话多少有些出人意料。

毕竟，Laravel 从 2011 年诞生以来，一直是 PHP 生态中最具影响力的 Web 框架之一。它将路由、数据库、身份验证、任务队列、邮件等常用功能整合起来，让开发者不必每次都从零搭建基础设施。

对于很多 PHP 开发者来说，Laravel 不只是一项技术选择，更是赖以工作的工具。

但 Taylor Otwell 观察到，AI 正在改变开发者选择技术栈的方式。

过去，团队选择一门编程语言，往往需要考虑开发者是否熟悉、团队能否维护，以及编写代码的效率。

现在，AI 编程工具已经能够帮助开发者跨语言生成和修改代码。语言本身的学习成本、代码编写成本，正在发生变化。

Taylor Otwell 甚至透露，Laravel 团队内部已经不再只使用 PHP。借助 AI，他们也开始使用 Go、Rust 等语言。

在他看来，行业正在进入一个某种程度上「后编程语言」的阶段。

他在另一篇发布文章中直言：「开发者可以轻松地使用任何自己想用的语言。」

这也让他重新审视 Laravel 的价值：如果 PHP 不再是唯一选择，那么 Laravel 能否将自己的开发理念带到其他语言中？

两个月后，Laravel Rust 给出了答案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

两个月，借助 AI Agent 重做 Laravel

Taylor Otwell 并没有停留在对未来的担忧上。

他在公开信中透露，“我还不想就这样结束与大家共同走过的这段精彩旅程。面对未来那些最具雄心的项目纷纷选择其他技术栈，我也不甘心只是安静地站在一旁观望。”

所以在过去两个月里，他大量使用 AI Agent，以此前难以想象的速度完成了 Laravel Rust 的初步开发。

他用一个颇有意思的对比来形容这次开发：借助这些工具，原本需要 15 年才能逐渐形成的 Laravel 体验，现在可以在两个月内重新构建出来。

当然，他也特意强调，「这并不是一个粗制滥造的 AI 分叉项目，也不是对你们熟悉的 Laravel 的精确复制。每一个 API 接口、每一项约定、每一页文档，以及你与 Laravel Rust 交互的每一个细节，都是由我亲自筛选和打磨的。」

那么，这套新框架究竟有什么不同？

首先需要明确：Laravel Rust 不是 PHP 的 Rust 扩展，也不是一个自动将 PHP 代码转换成 Rust 的工具，而是一套使用 Rust 原生编写的全栈 Web 框架。

它基于 Axum 和 Tokio 构建，采用全异步架构，覆盖了 Web 开发中大量常用的基础能力。

如果熟悉 Laravel PHP，开发者能够在新框架中找到不少熟悉的设计理念，包括：

* 路由与中间件： 处理 Web 请求、Session 和 API。
* 数据库与 ORM： 支持模型、关联关系、查询构建和数据库迁移。
* 身份验证与授权： 提供认证、权限控制和密码管理。
* 任务队列： 支持任务链、批处理和重试。
* 持久化工作流： 支持跨越数天甚至数周的工作流任务。
* 邮件与通知： 提供邮件发送和通知能力。
* 实时通信： 支持事件广播和 WebSocket。
* 前端集成： 支持 Inertia.js，以及 React、Vue 和 Svelte。

不过，Rust 版本也并非简单复刻 PHP 版本。

一个比较明显的区别，是它充分利用了 Rust 的类型系统。

例如，开发者可以通过 Rust 结构体定义用户提交的数据，并通过注解声明验证规则和授权要求。

这些检查不仅发生在应用运行过程中，部分约束还能够在编译阶段提前发现。数据库字段、模型关联、表单输入以及授权检查，都可以获得更严格的类型约束。这意味着，开发者不必完全依赖运行时测试来发现某些错误。

另一个值得关注的设计，则是 Agent Skills。

Laravel Rust 的新项目默认附带面向 AI 编程工具的 Skills，用来指导编码 Agent 理解框架结构、遵循开发约定，并生成符合框架规范的代码。

例如，当开发者让 AI Agent 创建一个用户注册功能时，Agent 不只是根据通用 Rust 知识生成代码，还能够参考 Laravel Rust 的项目结构、验证方式和开发约定。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

相比 PHP 版本，Laravel Rust 性能涨了 18 倍

这次发布最吸引眼球的，自然是性能数据。

Laravel 官方专门进行了一轮横向测试，将 Laravel Rust 与 Laravel PHP、Ruby on Rails、Django，以及 Rust 生态中的 Rocket、Go 生态中的 Beego 放在一起比较。

测试使用相同的后端应用，部署在 Laravel Cloud 的 Pro 4 GiB 实例上，数据库则使用 MySQL Pro 4 GiB 实例。

官方公布的峰值吞吐量如下：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=482d7f68&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEwdOsYJTibxWx9ibKaTk59jAjianT3QqReqlFoIJPB6ssQgxcDaAjSNDIjS6E96cQYFVTXtXP22zRicPLk8lnPZQCrSKqcfib8Bx1co%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Laravel Rust 达到了每秒 1774 个请求，而 Laravel PHP 为 97 个，前者约为后者的 18.3 倍。

除了请求处理能力，资源消耗也有明显区别。

在持续 50 RPS 的负载测试中，Laravel Rust 的 CPU 使用率约为 4.2%，内存使用量为 16 MB；Laravel PHP 的 CPU 使用率则达到 52.4%，内存使用量为 134 MB。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f8a5ea2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyvrF5ZTbCkfdr9o8P9EUAkWFRxiakDQXKibJAw9EB38xDpCq6Rm7xo3PwIy4ho8Fe2bwBBGqlUpC4uhc7ibvLQjaqOs1ZqPgfiaEo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

从这组数据来看，Rust 版本不仅能处理更多请求，在资源消耗方面也有明显优势。

不过，这里有一个需要说明的细节。

官方测试使用的是一个相对简单的只读应用，数据库中包含 200 条短帖记录和 10 位作者。它主要用于观察不同框架在特定条件下的请求处理能力，并不能直接代表复杂生产业务的表现。

而且，性能测试的对比条件也引发了开发者的讨论，尤其是 Laravel PHP 是否使用了充分优化的运行环境。

另外，Rust 也并非没有成本。在 Laravel Cloud 上，Laravel Rust 的冷启动构建中位数约为 3 分钟，而 Laravel PHP 只需要 27 秒。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e2a154a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEwlQ1LMXXqRIqVls3e8SyRwYdSePr5OiaC2oWibQljTEibrQCSR1ctJicQiaZfwCFwtwPc2icpmFN2I2x34sQiczlHuZ37lZrA4Lk4xLU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这意味着开发者获得更高性能的同时，也需要接受更长的首次编译时间。

对于已有 PHP 项目而言，这组数据更不意味着迁移就能自动获得 18 倍性能提升。Laravel Rust 是一套独立框架，并不存在将现有 PHP 项目一键转换成 Rust 的能力。

除了推出新框架，Laravel 这次还在做另一件事：让自己的云平台不再局限于 PHP。

同一天，Laravel Cloud 宣布支持更多语言和框架。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2bce5e21&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExvAUqDqTtYgJjuiaibZPVFy6nEkqUfNksXIerHMI7kwLZXN5gUxEooNCz7ic9bpRQqZaLv2Fp19ze2MnR0plEu4Q0ZYuOwHTgBUQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

此前，Laravel Cloud 主要围绕 Laravel 生态提供应用托管服务。现在，Ruby on Rails、Django、FastAPI、Flask、Express、Next.js、Nuxt、Rust 和 Go 等应用也可以部署在这个平台上。

这意味着 Laravel Cloud 正在从一个围绕 PHP 生态建立的托管平台，向多语言应用基础设施平台转型。

对于开发团队而言，这个变化有着非常实际的意义。

例如，一个团队可能使用 Laravel 开发核心业务系统，用 Python 运行 AI 服务，再用 Go 或 Rust 处理高性能任务。

过去，这些应用可能需要部署在不同的平台，使用不同的管理后台，分别维护数据库、缓存、队列和监控服务。

而 Laravel Cloud 希望把这些环节整合起来，提供托管数据库、缓存、队列、WebSocket、对象存储和自动扩缩容等能力。

与此同时，Laravel 还推出了 Cloud MCP。

借助 MCP，Claude Code、Cursor、Codex 等 AI 编程工具可以直接访问 Laravel Cloud，查看应用状态、部署日志，并在获得相应权限后执行创建应用、配置数据库、部署等操作。

例如，开发者可以直接询问 AI Agent：上一次部署为什么失败？

Agent 可以读取对应的构建日志，分析错误原因，并在拥有写入权限的情况下进一步部署修复。这让 AI Agent 的工作范围从编写代码，延伸到了应用部署和基础设施管理。

此外，Laravel 还宣布为 PHP 生态推出 Agent Kit 和 Converse，帮助开发者在 Slack、Telegram、GitHub 等平台构建和接入 AI Agent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

新版 Laravel Rust 引发热议

新框架的发布，也引发开发者社区的热议。

在 Reddit 上，不少网友对新框架表示欢迎。一位开发者表示，自己已经使用 Laravel PHP 很长时间，一直很喜欢这套框架，现在也很期待能够在 Rust 中体验相同的生态。

还有开发者认为，Rust 版本最大的吸引力并不只是性能，而是能够让自己更容易进入 Rust 生态。

但另一边，质疑声也不少。首先被反复提及的，就是这次公布的 18 倍性能数据。

一位 Reddit 用户提出了一个很直接的问题：这组测试是否公平？

他认为，真正运行高流量 Laravel 应用的团队，通常还会使用 Nginx、Caddy 或 FrankenPHP 等服务进行优化，而不是简单地运行一个未经充分优化的 Laravel 环境。

他还表示：「Rust 并不是解决负载和性能问题的万能药。」

在他看来，Laravel 真正吸引自己的地方，是它实用的开发方式，以及开箱即用的工程规范，而不只是运行速度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d756c607&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEyKfmZE0hSA2MZqp4GkDXORhvuo4T4qV3JjWZV35s9ILPTr9ib4gFicnJcAib6zP5PhXwdJRxmBTQ4Y0sZZmousmuFdX6NCqoPIRI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

还有用户注意到了测试数据库只有 200 条记录，认为这样的测试环境过于简单。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebdf6f60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEwvsjHib4yCJUG5UrMM9srvsvgEiaAYOicfVxxPpxX8aho9ze9XsDBoGMia7FY64hHOibn9fwFcDAb8CZlytyFicPD7r2psFgrvc70T4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

一条获得较多赞同的评论甚至直言，PHP 在很多实际业务中根本不是性能瓶颈，最终限制应用吞吐量的往往是数据库。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75a24eb1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEx1ffQq80sibjtepJINNZibgSmdmRHU3BoxfU2rlErXkVAapZsSdNvUJbjNPHzicWQGqBIkOrrntQl0X0ibEdISg14mUZNwsmxA6SA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这也是一个很现实的问题。

对于大量普通 Web 应用而言，数据库查询、第三方 API 请求和业务逻辑才是影响整体性能的关键因素。

即便换成 Rust，如果数据库本身已经成为瓶颈，也不意味着整体性能就能提升 18 倍。因此，这组数据更适合用来观察不同框架在特定条件下的资源效率，而不是直接作为项目迁移的决策依据。

当然，也有开发者认为，Laravel Rust 不一定是为了让所有 PHP 用户迁移，而是为那些希望使用 Rust、同时又喜欢 Laravel 开发体验的人提供一个新选择。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1f2214d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0jqAkXB2hEohZkOqYzXVsmJtnNRQncYh54ZQOpcC5ZGSicYFgtBZP4w%2F640%3Fwx_fmt%3Dpng)

15 年 Laravel，想把故事继续写下去

其实，对于 PHP 的未来究竟会如何？

回到 Taylor Otwell 的那封公开信，他也做了一个承诺：

我想把话说得非常明确：Laravel PHP 不会消失，也不会进入维护模式。

如果你已经将自己的公司、团队或职业生涯托付给一个 Laravel PHP 应用，我希望你对它的未来充满信心。每天都有数百万个应用和企业依赖 Laravel PHP，我非常重视这份信任。这些应用不会被抛在一边，任其停滞不前。未来几年，它们仍将持续变得更快、功能更强大，开发体验也会越来越好。

我们将继续加大对 Laravel PHP 的投入，本周就会推出全新的 Agent Kit。每周发布新版本的节奏不会改变，新的便捷功能和特性也会持续推出。同时，在 Laravel Rust 探索新方向、取得新突破的过程中，我们也会将更多具有前瞻性的新能力带到 Laravel PHP 中。

这两个框架将并行开发。今天，我对 Laravel PHP 的自豪感和投入程度，与它诞生第一天时相比，没有任何改变。

对于 PHP 开发者来说，这或许不意味着必须换掉手中的技术栈。

但对于一个已经走过 15 年的开源框架而言，如何在 AI 时代继续吸引新项目、新开发者，确实是一个需要认真回答的问题。

Laravel 的下一个 15 年，已经开始了。

来源：<https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework>

<https://laravel.com/blog/a-letter-to-the-laravel-community>

<https://laravel.com/blog/laravel-rust-benchmark>

<https://www.reddit.com/r/laravel/comments/1yabmcw/laravel_rust_is_here/>

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1b07dfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QMEd7JV6oohKJ9SgkGkTiaBZrGggH6QSVG8H5WfZpfYbcGVO12h6PPfQ%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D23)

# [冯骥问“没有工作需要人了怎么办”，造AI的人说：“人必须守住对AI的最终控制权”｜万有引力](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839224&idx=1&sn=3a0ee57583a1bc10945c3a330d6f8a30&scene=21#wechat_redirect)

# [删掉Linux，程序员手搓24KB汇编操作系统直接跑大模型！开机仅需74毫秒，速度还快了54%](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839205&idx=1&sn=8d23b91cafec56074674af99b89483cf&scene=21#wechat_redirect)

[一次对话上线：开源大模型 0-day 部署实践——华为云 ModelArts × 昇腾 NPU 上的 vLLM-Ascend 部署 Skill 工程落地](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839291&idx=1&sn=5987604471191aa9cd822f14c57f3e9d&scene=21#wechat_redirect)

加入 CSDN 读者俱乐部 · AI Dspace

这里汇聚关注 AI 技术与产业发展的开发者、技术爱好者和行业实践者，一起交流大模型、Agent、AI Coding、AI Infra 等热门话题，分享技术干货、前沿洞察与真实实践。

还可以第一时间获取 CSDN 精选内容、技术活动及专属社群福利。

扫码加入 AI Dspace，和更多同行者一起探索 AI 的无限可能！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=916ae230&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEx6MWxuFC11CgoqfjZqvyKK74xddhY2FB4JanZCrJEcvDsGhVC6tw4cD8rheibagSiawT599vSiayD0Cpjia2pDdXHzQia86tLpU2RU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=89d8ed6f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839348%26idx%3D2%26sn%3Dcc4d9d0400a82c2581a497ba1a868ee7)

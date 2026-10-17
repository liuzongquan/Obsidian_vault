---
title: "Node 中文周刊 #246 - NodeConf EU 2026 演讲视频上线"
source: "印记中文"
category: "综合"
score: 62
published: "2026-10-17T19:12:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550235&idx=1&sn=9f3715a273a695037295d8a2ac4da6b7"
tags: ["NodeConf EU 2026", "Node.js v26.12", "AWS Lambda"]
---

# Node 中文周刊 #246 - NodeConf EU 2026 演讲视频上线

Node中文周刊第246期汇总NodeConf EU 2026演讲视频上线、Node.js双版本发布及AWS Lambda Web Functions等更新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550235&idx=1&sn=9f3715a273a695037295d8a2ac4da6b7)

## 内容

原创 印记中文团队 2026-10-17 19:12 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=461fcce6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfzWuAnIXnNQLCLddicUkGTOCXZK6CEt53ZUI1d0icwvbZEeq3Xhic77yq9KPXCJAQm9A9icHicl4saUPhDicnPWUkjmz0wZiajc8vOaOY%2F0%3Fwx_fmt%3Djpeg)

本期看点：NodeConf EU 2026 全部演讲视频发布，涵盖 FFI、Emscripten、WebAssembly、V8 堆管理等主题；Node.js v26.12.0 与 v24.22.0 同时发布；AWS Lambda Web Functions 支持标准 HTTP 应用；Node/Bun/Deno 的 WebSocket 服务器做了基准测试。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd4c0147&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzofxMguu6MIWh6FZLc0oHQTkwJodHwP36NZVMiblSsY4lfTPPjW9qs3xHhvsxo44BO6FwDApOIVuMpOdwhSqZNkgIHYhyzic28I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：NodeConf EU 2026 全部演讲视频正式登陆 YouTube，涵盖 FFI、Emscripten、WebAssembly、V8 堆管理等主题；Deno 宣布加入 Cloudflare，负责把 celld 合并进 workerd；Node.js v26.12.0 与 v24.22.0 同时发布；AWS Lambda Web Functions 支持标准 HTTP 应用；Daniel Lemire 对 Node/Bun/Deno 的 WebSocket 服务器做了基准测试；TanStack Start 1.0 进入稳定版。

> 编辑：TimLi

🔥 本周热点

▶ **NodeConf EU 2026 全部演讲上线 YouTube** —— 几周前在意大利举办的 NodeConf EU，演讲视频于今日正式公开，覆盖 Node 新的 FFI 特性、Emscripten 与 WebAssembly、V8 堆管理 和性能剖析 等话题。NodeConf EU / YouTube

**长按识别二维码查看原文**

<https://www.youtube.com/playlist?list=PLHJJhUxJCR0c>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d965d73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyogRVfc9zpxy76AeXRcnDOic4SuvdOYDFMyc3G4XeLMBMmU7m8LnfltSYjwEA5f42IJMb3PzCic0xlJwibgyJcxZdy5Qg8Wtv0ns%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**使用 AWS Lambda Web Functions 部署 Node 应用** —— 亚马逊推出 AWS Lambda Web Functions，允许在 Lambda 上运行 **标准** HTTP 应用（使用 Express、Hono、Fastify 等），无需围绕 event handler 重写代码。Wood, Wendt, and Karak (Amazon)

**长按识别二维码查看原文**

<https://aws.amazon.com/blogs/compute/exploring-aws-lambda-web-functions-for-building-web-applications/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48b03fb3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy1NDHicBwHjwtQy1KHTJziaiaFjVvOgQBmShFMeVto5GxlQhZibtmJj4U82S8hzM9LibBW1oLmURUPTHxUDaJYmxFkC1K7YpibzyYBM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📊 **JavaScript 中的 WebSocket 服务器：Node.js vs Bun vs Deno** —— 令人欣慰的是，Node 26 配合 uWebSockets.js 在这一轮胜出，延迟已接近 C 的低水平，领先 Bun 和 Deno。Daniel Lemire

**长按识别二维码查看原文**

<https://lemire.me/blog/2026/10/10/websocket-servers-in-javascript-node-js-bun-and-deno-in-2026/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=42a4b2cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfymEmReLs7VAocNs6kicNybVC4oRkFUOCAhCg0c7e5icMefTvNicHAPDatQ0AcUX34O9Qyrf73TvW5sx6jTMB8A8LMKZ9K3U935NI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* Deno 将加入 Cloudflare，负责把 celld 合并进 `workerd`。Deno 本身将获得为期一年的更新，之后希望转为社区维护。

  **长按识别二维码查看原文**

  <https://deno.com/blog/cloudflare>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5743226f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwcnEkxAiaGhzicpzviaNMRmCQ9UibEcdmAsgVia0aVlOJ8NNm5SZQCrVasIibPUkLib6JLOV2QbAvqOwzP6ENs14w1zOK7O1qIf0z0EI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Node.js v26.12.0（Current） 已发布。配置文件 进入稳定，可用于配置 runtime、test、watch 与权限等设置。

  **长按识别二维码查看原文**

  <https://nodejs.org/en/blog/release/v26.12.0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=80a65224&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwjKRian3byAvnaxQxS23ZBMLAy8pZjCHGESCCrybENRleIcmFsb2K9ToiaAUpUZRraD3Udm6vz7eickeSKO72zwyG6fsdgtYg3Ks%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Node.js v24.22.0（LTS） 也已发布，把 `util.throttle` 与 `util.debounce` 引入 LTS。

  **长按识别二维码查看原文**

  <https://nodejs.org/en/blog/release/v24.22.0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=705337f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzKic28Zibo1uKOyM4T81jDwGCVVKPPkeeFouzDG5Wg6gwYKwDsNeXsfYk8p8lRBichSsL40fMA0X3DWCBVHK7IYgcPsElzrU3wUQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🔒 Node 预计于下周三 10 月 21 日发布安全版本，覆盖 26.x、24.x、22.x 等分支，修复至少一个 HIGH 级别漏洞。另外，Node 24 在 10 月 20 日进入维护期，Node 26 在 10 月 28 日成为 active LTS，而 Node 27 的首个 alpha 也预计在当天发布。

  **长按识别二维码查看原文**

  <https://nodejs.org/en/blog/vulnerability/october-2026-security-releases>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db70389b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzoYIplrC2k7ushnsobnYgTO8eN1pTFvraynNJAz5z4Elib0NOvIGV3EhibibS93BSBsRRFVPyWVYfVzRn9hTPzTVic9LkraTWVcicE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **Zod 4 让我们的 CPU 占用大幅下降** —— 从 Zod 3 升级后，CPU 占用最多下降 31%。Chris Arderne (Trigger.dev)

**长按识别二维码查看原文**

<https://trigger.dev/blog/zod-4-got-rid-of-a-bunch-of-cpus-for-us>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52f5a322&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyicWeXxh7q6OmUJ2ic1ppJ0Oa4Qcj28dxa6WV8BpiaPqsnDs6Yib9Uuu0I8vax4GnoSTCmmppleJN19VCSBdRNXsPh2JZCLZWAJDY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **更快的 Node.js，关键在于"做更少"**Ishtmeet Singh (NodeBook)

**长按识别二维码查看原文**

<https://www.thenodebook.com/blog/fast-nodejs-doing-less>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c7efe9cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzLApTGI33molPWObgicbPJEtXdhR6Dgs6WACbOyJnNQiaopzQbS06vf877hXEhSzORmw7biaPzicFDxWxSZjGkNUj4ia89cGqoXfbg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **Deno 令人失望的"消亡"**Brett Chalupa

**长按识别二维码查看原文**

<https://brettcodes.com/the-disappointing-death-of-deno/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ffba8a0b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwmEymd95VFj0sfZS99ze1WxALmfEk7TpzwCaVv1hCp3h6pvkw63kMIuLvCMuya0NYcQQO6JQ9ibxk6Slic9qf9KiaOB0WKcPJrao%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9e5fd60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfxD8tQegStyrZPI1UfxwDX1yDw2MuMRGEjLF0gBtDLnLFOkCMsEzxJiccZj6O80uYUjj7eC6ic2BqibfqQ7ocqjBYbZUAeb2Z2bOM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Skia Canvas 4.0：Node 上的高性能 Canvas 环境** —— 基于 Google 的 Skia 图形引擎，效果与 Chrome 自身的 canvas 接近。支持 GPU 加速，可将图像、路径、字体、形状等渲染为静态图片，**也可**在本机窗口中实时呈现。v4.0 更快、更轻量，并新增原生 PDF 加载。GitHub 仓库。Christian Swinehart

**长按识别二维码查看原文**

<https://skia-canvas.org/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f5c40406&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzEJpVz4icnkOCR4XFEEnWgKobUicakOMpEdFetzHz1bQMdTTEZVN7qvVDIia3gv54IGlOCIXvp6lyxNfhXGTO0uM14iatJUuxq4V8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**TanStack Start 1.0：全栈框架进入稳定版** —— 这个日益流行的 React 与 Solid 全栈框架正式稳定，带来类型化的服务端函数与流式 SSR，可部署到 Node、Bun、Cloudflare Workers 等平台。这是它与 Next.js 的对比。Tanner Linsley et al.

**长按识别二维码查看原文**

<https://tanstack.com/blog/tanstack-start-1-0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fdaf94a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyKQweAbemx82WBNgnpCibaZDLyWaDhUmFcGHVLiaBia4c7dzCvZvCoK9b9W2eYsK0DSme9DLSlwTtFoicMXibcNwg2y1icYxHPuJk8w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**ImapKit：可脚本化的 IMAP 服务器，用于测试邮件客户端** —— 一个可嵌入测试的 IMAP 服务器，提供内存邮箱、对众多 IMAP 特性的扩展，以及可脚本化的"故障"用于测试健壮性。可以在测试中运行，也可通过 REST API 由其他语言驱动。Postal Systems OÜ

**长按识别二维码查看原文**

<https://imapkit.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1afd4695&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwrzjuFLzFOdv09UAy8kKrXVkIuxUjyB14FCwDj1jBplibicutgnwS6YEO8aT3xMsFoW6IHcG0w0m3EpVgqYm57VazfjgQLVapfo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

> 🗣 **Hacker News 上听到：**"为什么要重写 Node？它能用。边际的性能、用户体验或安全收益都不足以支撑。" —— Ryan Dahl 在 Deno 加入 Cloudflare 的消息下评论道。
>
> **长按识别二维码查看原文**
>
> <https://news.ycombinator.com/item?id=50023277>
>
> ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1d2f8c5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxGE3xm2KUle6diaGKfZO9aN8ia6wEttXThDvWp6OburBhN1ic0XiaiaAeCF1jwP5AwFUibHYo0E62ibjrbWll6mIJwD7sjPjNichdJWbU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Node.js v26.12.0** —— Current 分支发布，配置文件功能正式进入稳定。
* **Node.js v24.22.0** —— LTS 分支发布，把 `util.throttle` 与 `util.debounce` 引入 LTS。
* **Express v5.3.0** —— 没有重大新特性，但修复了大量 bug 并做了小幅改进，包括安全性方面的改进。
* **caniname** —— 用于检查项目名在 Netlify 和 npm 上是否可用的 CLI 工具。也可以轻松添加对其他系统的检查。
* **fast-cli v6.0** —— Sindre Sorhus 的下载/上传速度测试工具。简单的方式是直接执行 `npx -y fast-cli` 来快速测速。
* **p-queue v10.0** —— 带并发控制与速率限制的 Promise 队列。v10 零依赖，并改为 `EventTarget`，任务在调用方的 `AsyncLocalStorage` 上下文中运行。
* **actions/setup-node v7.1** —— GitHub 官方的 CI 中安装 Node 的 Action。现可从 `mise.toml` 文件中读取 Node 版本。
* **Happy DOM v21.0** —— 无 GUI 浏览器的 JavaScript 实现，常用于测试。v21 默认禁用外部样式表与 `iframe` 加载。
* **p-map v7.1** —— 用于并发处理 promise 的库。新增 `pMapSettled`、对象和 `Map` 的 keyed 变体，以及用于提前退出的 `pMapStop`。
* **RandExp.js v0.6** —— 按正则表达式生成随机字符串的库。
* **node-oracledb v26.0** —— Oracle 官方的 **Oracle Database** 驱动。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1f74f2f5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550235%26idx%3D1%26sn%3D9f3715a273a695037295d8a2ac4da6b7)

---
title: "Node 中文周刊 #250 - node-skills：让你的编码智能体了解现代 Node.js"
source: "印记中文"
category: "综合"
score: 65
published: "2026-11-21T16:16:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550640&idx=1&sn=b7e914d568a6ee13fabadb5e716051ad"
tags: ["node-skills", "Coding Agent", "npm镜像"]
---

# Node 中文周刊 #250 - node-skills：让你的编码智能体了解现代 Node.js

Node中文周刊第250期介绍James Snell的node-skills项目，为编码智能体补充node:sqlite等新特性知识。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550640&idx=1&sn=b7e914d568a6ee13fabadb5e716051ad)

## 内容

原创 印记中文团队 2026-11-21 16:16 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1214bcf6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxYVkUmx4IVYt0P2snVVmoBmOm2I6PfIg2dkoPX0CcabRtM0Bjos6FGpBj9GQ8fy9ECWnldB4VajIialsuIDbibq1HAaI9PEHMZ4%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=566af375&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfy0bOmic6KAzWpDmfXwheUSlU5F5MEj0u5mticSlVS0NqJVc7XRLCZRQ4Bz5KNe7PYt1JKBr44IhrIqC7cibhrZgAmX3eaCL3Hia8I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：node-skills：让你的编码智能体了解现代 Node.js; Express v5 的路由现在会为所有中间件、路由处理器与 `router.param()` 回调发布 Node TracingChannel，APM 不必再靠猴补代码；「绿色线程」在 Node 中的实现方式与局限；vlt 向所有人开放 npm 镜像，安装速度可提升 20–70%。

🔥 本周热点

🤖 **node-skills：让你的编码智能体了解现代 Node.js** — 如果不给点额外指引，LLM 很容易用不好 Node 近期新增的功能。James 的 agent skills 为你的 harness 补上了 `node:sqlite`、`node:ffi`、权限模型以及测试运行器的新特性等知识。James M Snell

**长按识别二维码查看原文**

<https://github.com/jasnell/node-skills>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7f902369&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxGgnRV6lpSVMNeoqpPvjdjYXSOLQFFHCicey3V7mFnQljfMvHU9U8v2g2J85t5EL7bSYkcTN82OguU7sIEQY4drRJg0sbpAkBg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**vlt 向所有人开放其 npm 镜像** — 干净的安装往往要花大量时间下载 npm 包元数据。而 vlt 的 npm registry 镜像提供的元数据少得多，安装速度因此可以提升 20% 到 70%。现在不再需要账号或 token，改一下配置就能在 npm、pnpm、Yarn 等工具中直接使用。Erick Wendel (vlt)

**长按识别二维码查看原文**

<https://vlt.io/blog/free-public-npm-mirror>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2975014d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxCeyzeTNOgU2EfqVx6D3YeznTpOOaIBcl2soXVNNkGTjlgTv5qJU1dic1MHLOmeDQ5dH4mIBmTyxjdBuYdK7ibPkmLjXeYcqGWo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 如果你要切换 registry，pnpm v12.22 现在会针对你切换到的那个 registry 重新检查发布时长与信任策略。

**长按识别二维码查看原文**

<https://github.com/pnpm/pnpm/releases/tag/v12.22.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bcb9d7f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxhqQicXiaak5w4xylo25tEiaiaRYxGV9BRicPkYuhmFDyj8GJyVDdFgeYCqflBcU4wcr33eF1WHQ9sMEsToWjyk1cauNLwfdpcr7wM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* Node 已经内置了 `simdjson`，而它的共同作者 Daniel Lemire 提议新增一个 `node:json` 模块，以更快、更惰性的方式解析 JSON。

  **长按识别二维码查看原文**

  <https://github.com/nodejs/node/issues/67504>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cbd988f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxKTpL6pAHQ4OcIsPr30tc5s9p06UQR0esQ7gWAVPK4l7ViaS3bn76hzgJE34Jb1AUp8huibIXvVEGXhQoyvHUgNmK85e54IFPok%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 💰 OpenJS 基金会正在推出 OpenJS 广告网络（OpenJS Ad Network），为其旗下包括 Node、Express 与 Fastify 在内的项目筹款。好消息是，它不会做任何行为定向或第三方追踪。

  **长按识别二维码查看原文**

  <https://openjsf.org/blog/introducing-the-openjs-ad-network>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b7c315cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzRfMmHuT7V6XhAqrNQcP36NY5tTmlSOnIibibPFuO5QzNr1tGVBuETtBP2icZLw2jiaknMydLlHfFdWiaDRfzsKmkkBGNtgjXbWG3o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 如果你在 Node v24 上跑长期存活的 HTTP 服务器，有个设置值得检查。一个团队把持续增长的内存 追溯到了 v24.18 更大的默认 `Buffer.poolSize`，把它调回 8192 即可解决。

  **长按识别二维码查看原文**

  <https://github.com/nodejs/node/issues/67235>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8aa47f41&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyYQ6AeMibiaPiappoEPDUeEfa4sLiaTlG25jkUExJmyuiaoK5NJV4Fg5miceVa6pPC4lqrcWict5ib1anGlEz5zyBD3PMsWG2PpPzOW3c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Node 默认允许 TLS 1.2 重协商，但它正在被废弃。计划是在 Node v27 中默认禁用，同时为遗留服务器保留通过 `allowRenegotiation` 选项开启的支持。

  **长按识别二维码查看原文**

  <https://github.com/nodejs/node/pull/67532>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=192f0b37&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwicHpAWnP53HlY7ZMYiaoCer1YUoFrtVVLEBibkfcntrqQyHHnEN2AQKrU7m4qkkYzdRX4BBDt9AQSI52kowSqrzr9vibwwXGpzbY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Express 从此「天生可观测」** — 别再猴补代码了！Express v5 的路由现在会为所有中间件、路由处理器与 `router.param()` 回调发布 Node TracingChannel，APM（或者你自己的代码）可以从任意位置订阅，从而拿到耗时、错误与路由模式。Abdelrahman Awad (Express)

**长按识别二维码查看原文**

<https://expressjs.com/en/blog/2026-11-17-express-tracing-channels/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d981dbae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxGW0wwHKUlqSkAZaD5ujXicWx7hC2snt2aAIibIhM2OP5UPeeEic5y1sdmusmLOaeA5rFzpVKCb4os99aYuPbMP7LRSPDeBFb9QE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 相关消息：OpenTelemetry 的 JavaScript SDK v3.0 也已发布。它现在要求 Node v22.15+，提供了规范的 ESM 与 CommonJS 导出，并让日志变得稳定。

**长按识别二维码查看原文**

<https://opentelemetry.io/blog/2026/otel-js-sdk-3-0/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c70a7e69&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzgWibaaUFIPwibGj4ibtLkNyEibbzrv95TRmvjNjQicDsDOEP0aqhDBD2ibfEPicG4oD7C6SRwJ66tqWnq56GmJ0LAPtXXtiaia4ia7BNsA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**「绿色线程」在 Node 中会如何工作** — 上周我们介绍了 James 那份为 Node 添加实验性 `node:green_threads` 模块的 PR。这一次，他在博客里讲解了它的实现原理、与 worker 线程和 `vm` 上下文的对比，以及这种方案的局限所在。James M Snell

**长按识别二维码查看原文**

<https://www.jasnell.me/posts/green-threads-in-node>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85fdec3a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy6WoPsA4vwGkTiakB8rPibOIjkXOyvOzXZyMlLsF5Cqlc4WNM4OBreQJuA9ncL4LicibK1T5qYN0o1lRSupFXPdf9eLykZnpbWaFY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Resend 为何把邮件 API 从 Node 迁到 Go** — 一篇来自知名邮件服务提供商的案例研究——它可是出了名的 JavaScript 出身。内存与 CPU 占用的显著下降，是最明确的收获。Resend

**长按识别二维码查看原文**

<https://resend.com/blog/migrating-our-email-api-to-go>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19c08b32&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxwZgTA6MWRwWJ8UUicjjLibDA2Vtk0CBnu1AMDMUyXSGuMvAiamptBqIzKqqYAzsKFt5lqSUml6WQzIoUu9anXc3B2VFO4TSR0Zo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **剖析一次 Node 站点构建：分阶段的事件循环利用率** —— 那 57% 的「空闲」时间，其实是一个缺失的缓存造成的。Maris Stella Labs

**长按识别二维码查看原文**

<https://marisstella.app/writing/the-idle-time-was-a-missing-cache/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b872e5f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxFqiahpI4xice2TcNtjGWPicrHfKVtic4VZY02dYyGWkBpClnYK1GD5MpeYFmxibnpBbc5R0QFrmGclLyIYZGb1kTDFFMtZMCShK14%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **当漏洞链成为主角，每一处安全弱点都很重要**Liran Tal

**长按识别二维码查看原文**

<https://lirantal.com/blog/every-security-weakness-matters-vulnerability-chaining>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8dc02b2a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzbUDc4w1zhP2oA4um6cDeVezP7mc5icDqJzpBWotluLK0fnNNo3V6b5Jd5cmpDU9LhJ1ru773hT8H0CPUMgy4I1N3e4ccnaI8E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📊 **在 Node v26、Bun v1.4 与 Deno v2.9 上对 Express 应用做负载测试**Huseyin Babal

**长按识别二维码查看原文**

<https://huseyinbabal.dev/posts/node-bun-deno-express-load-test/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ec0b59d0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxFYjy7QGH5R7KPCoTY3WnVVyMOGKrKAWHa76xrK25FFFo03UNJHPOkqRC90YrF4lib4k0icGiawxkR2XFqCBl7NBSNV9KXbMO4xk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=24a423ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfyicA7IY0OT1KoBIZlQy7ZwGQpajo4OTRy068BRnVHjyianZibMKC2RkfLBxIk8BW3PPUlzhsvGKjrpYEuyicc5kXUepBWANF55YOE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Replay Node v26：面向 Node 的「时间旅行」调试** — 如果能在 bug 冒出来之后再补一句 `console.log`，是不是很棒？Replay 的「时间旅行」Node 构建让这件事成为可能，Mark 演示了它如何录制一个 Next.js 服务端，并从中取出应用原本并没有记录的数值。注意它仅支持 Linux x86-64，而且上传你自己的录制文件需要一个（免费）账号。Mark Erikson (Replay)

**长按识别二维码查看原文**

<https://replay.io/blog/replay-node-26>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75773680&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzfrQ26yEibODFDdsibEvANcK716nFsQlHdfDJFgWewJZMGZIylPoR2bq9cVuMQpxLGFfxhaujL5UDcAXbRreYFS8FsacKwAmUaQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🔒 **Secretlint v14：在提交之前拦截凭据的检查器** — 一款用于在代码中查找 API key、token 及其他机密信息的 linter。如果你让智能体替你提交代码，这会是一款非常实用的工具！官网介绍了如何用一条 `npx` 命令开始使用。Secretlint Team

**长按识别二维码查看原文**

<https://github.com/secretlint/secretlint/releases/tag/v14.0.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e84f4d24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfx6lMziaf4tBHbgUxZToy4d6cZsia41ZzqO5ibkUyshjfJN2zOGg7DYO89a3cMo6lXAibdvz7aiaksgQYfo2l82muU9lPXr4UOPHrcQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**npkill v1.0：不再局限于 node\_modules** — `npx npkill` 一直是清理臃肿 `node_modules` 目录的好办法，而它现在还支持其他生态与构建产物，比如 Next.js 与 Python 生成的那些。Juan Torres

**长按识别二维码查看原文**

<https://zaldih.com/en/post/npkill-1-0-0/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15e3d3bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxUDDj44BHDPFzULAYd3KLed04ex6ejX2DgYpbw5rma3GDs7zavic1HPSkjqJjicDDUDDleFEVZxaGnYVcSlAhRPIxmSjsxnUv5U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**BrowserPod v4.0：在浏览器标签页里运行 Node 与 pnpm** — 一个 WebAssembly 微虚拟机，可以在浏览器中原样运行 Node.js v22、npm 与 pnpm v12。现在它已免费开放，你甚至可以立刻在一个 Vite 项目上试试。Leaning Technologies

**长按识别二维码查看原文**

<https://browserpod.io/blog/browserpod-40/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f43643e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyl0LVZQZqiaNHKxTxJmiaWAaOcGysSDpdVqP0h6dFh622ezxqCpHicUuTTFQ8EFQ07V2zHWMRmFo26p9oL09m4DOUdOnouUu5bm8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

* 📊 e18e 正在追踪各框架的服务端渲染性能，覆盖 Next.js、Nuxt、Astro、SvelteKit 与 TanStack Start。

  **长按识别二维码查看原文**

  <https://frameworks.e18e.dev/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bc57ce71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwibYLc9D0kufm56SNQXcf0icqhe3HDgmhxRqBakyfnTCNDacMjyHC7RySvuvA1mr8d0PhV2Sugeu7dy9c1ZcKRRoQdc7FbLNZF0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🔒 Bun v1.4.5 是一个安全版本，包含大量修复，影响其对 Node API 的实现，比如 `node:tls`、`node:http`、`node:https`、`node:dns`、`node:quic` 与 `node:zlib`。

  **长按识别二维码查看原文**

  <https://bun.com/blog/bun-v1.4.5>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=272572df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwexN8NQKazSDibaanib0C7SAFm4UEIk4fTLUvUlJiakHgOdZAZPTzOstswJHQmRLPgicRVOt7eo1GvcY8OibNyibBw0y6bhiayMImybw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Text.js 把 React 应用渲染在浏览器的 DevTools 控制台里。它支持键盘输入、路由与 Suspense。其中一个 demo 在 `console.log` 里重建了 OpenCode 的终端 UI。为什么？我也说不清。

  **长按识别二维码查看原文**

  <https://textjs.org/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4847426f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzKDU5NJzxFzibUWnbkWG16ubBfqRAyujEGmicbhLVUcHeIBEXaCqLZDvyn1UYlFJINJMZ7HgicbbdZXuKOs3ysAoutb23Ar4GZ4I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* jQuery v4.1 与 v3.8 发布了。v4.1 暴露了重定向 URL、可以序列化表单关联的自定义元素，并加快了 `uniqueSort`。v3.8 回移植了大量修复，并废弃了在 v4.0 中移除的那些 API。

  **长按识别二维码查看原文**

  <https://blog.jquery.com/2026/11/17/jquery-4-1-0-and-3-8-0-released-passing-the-torch/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=522dc490&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyePkAfnQaMDh0mJgpDqTdaicfGLDntjItf5AP9jGZvtKE4iajKU9C2wWxibtE4KwWfVmnq8jZBdGuWyyyhz6w4KdJDV4YJQBKYicE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Node.js v27.0 Alpha 0.1** —— 为 `node:crypto` 增加了 X.509 证书与 CSR 生成能力，以及 subprocess.timedOut。紧随其后的 v0.1.1 则为 macOS 用户带来了已公证的二进制文件。
* 🎬 **Mediabunny v1.66** —— 一套在 Node 与浏览器中读写、转换媒体文件的强大工具包。它带来了一次漫长的 AI 辅助审计中所发现的大量修复与改进。
* 🔒 **ws v8.23** —— 这款备受欢迎的 WebSocket 客户端与服务端库修复了一个内存耗尽漏洞，该漏洞可通过向连接灌入 ping 触发。
* **semantic-release v26** —— 这款自动化版本管理与包发布工具（官网）。现在要求 Node v26.13+，并捆绑了 npm v12。
* **nano-spawn v3.0**、**quick-lru v8.0**、**debounce v4.0** 与 **crypto-hash v5.0** —— Sindre Sorhus 那几款小巧工具的新大版本，如今都要求 Node v22。
* **nvm v0.41** —— 这款 Node 版本管理器现在能识别 Node 新增的 alpha 发布渠道。
* **onvif v1.1** —— 一个 ONVIF（IP 摄像头常用的标准）客户端库。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=eee42f16&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550640%26idx%3D1%26sn%3Db7e914d568a6ee13fabadb5e716051ad)

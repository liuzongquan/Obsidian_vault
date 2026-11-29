---
title: "Node 中文周刊 #251 - 你的工具可能导致 npm audit 的结果被掩藏"
source: "印记中文"
category: "综合"
score: 66
published: "2026-11-28T22:10:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550719&idx=1&sn=4a855b24c93ef3dfbd55145ff2ebedfa"
tags: ["Node周刊", "node:sqlite", "npm audit"]
---

# Node 中文周刊 #251 - 你的工具可能导致 npm audit 的结果被掩藏

Node 中文周刊第251期：Next.js vendor 依赖掩盖 npm audit 结果，node:sqlite 在 Node v27 alpha 转为稳定。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550719&idx=1&sn=4a855b24c93ef3dfbd55145ff2ebedfa)

## 内容

原创 印记中文团队 2026-11-28 22:10 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2349588&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxS0tkbz3vAWCLyDEq0PusGa9cmib8LOyt2GZGiavnPJcBUYe62CJsgibezvNkKPT7hmr20Yic9nmaBK36fmSDKXu08ang9toBgFRY%2F0%3Fwx_fmt%3Djpeg)

本期看点：Next.js 如何因为 vendor 依赖导致 `npm audit` 的结果被「藏到地毯下」；内置的 `node:sqlite` 模块在 Node v27 alpha 中正式标记为稳定，且无需任何原生插件；Evil Martians 质疑「TypeScript 能让编码智能体写出更好的代码」这一流行说法。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ec07b099&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzgiabJv94jStzfOeRxKBuoIxL3icdzAoUrTdlaibodFAQG8VGLltQlYnyBkFpibIPibT8hPw0rqYH1K4DH045WDB7m2SUqUPh2MMzk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Next.js 如何因为 vendor 依赖导致 `npm audit` 的结果被「藏到地毯下」；内置的 `node:sqlite` 模块在 Node v27 alpha 中正式标记为稳定，且无需任何原生插件；Evil Martians 质疑「TypeScript 能让编码智能体写出更好的代码」这一流行说法；Jimp v2 带来纯 JavaScript 的图像处理与绘图 API。

> 编辑：TimLi

🔥 本周热点

**你的工具正在把 npm audit 的结果藏起来** — 对一个全新的 Next.js 应用运行 `npm audit` 可能显示零漏洞，但若对它打包进来的依赖单独做一次审计，结论就完全不同了。Zach 揭示了 Next.js 如何通过 vendor 依赖「把审计结果藏到地毯下」，并做了 📊 原型污染报告，依据审计结果为流行框架的包排名。Zach Leatherman

**长按识别二维码查看原文**

<https://www.zachleat.com/web/npm-audit-report/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b3a6ff49&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxKFRmjfqOt9Xglsz9D8epFbmuGqlPtxaxSp0eLJiag4zx4q4ll2TN8mbvRpbkcib0mxzQDbKg2R7x7vfyib92GqeDG8XJPub4oVI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**`node:sqlite` 现已标记为稳定** — 在实验性亮相两年多之后，Node 内置的 SQLite 模块 随 今天的最新 Node v27 alpha（0.2.0） 正式转为稳定，而且无需任何原生插件。Node.js

**长按识别二维码查看原文**

<https://github.com/nodejs/node/pull/67654>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b0bb2be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy9IeaZzqupgz7OU4zY6anicia9lseDfv7V78GicsAy2D3ANghWibyPk9Y8IPib1ic8Iic2JBCQ9sia4ccDhkKaVxXia9rICL9EXWicxcODo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* AWS Lambda 现已支持 Node.js v26，既可作为托管运行时（Web 与 Event 函数均支持），也可作为容器基础镜像（仅限 Event 函数）。

  **长按识别二维码查看原文**

  <https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-nodejs-26/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc838a33&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxDNRt7UTaAwOH0ttAC4GVSeGv1ysfp3sXkZBstD1Od51wXsNa5licMdTicW5csmnRxX941Z0pA1n3ES0qVgzuGTYzKPpCxicHicBQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* ⚠️ 多个 Fastify 插件刚刚集中发布了安全修复，其中包括 `@fastify/express` 与 `@fastify/middie` 的严重中间件绕过漏洞，以及 `@fastify/reply-from` 的请求走私漏洞。

  **长按识别二维码查看原文**

  <https://corgea.com/research/cve-2026-133120-133250-133212-124289-fastify-express-middie-reply-from-november-2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=beec5cbd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwgPGAdqe9pFGZ3V4yucs32mt6MDWDGCWrjsmPwOD7mnH8UhrVVvwMibsbx5fHKFTQ4XGUiaFA61orAJwOCovlXF1xl8TNuokfak%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 💡 一个开放 PR 提议为 Node 加入内置的 pprof CPU 性能分析器，移植自 Datadog 的工作，目前评审者仍在争论实现方式。

  **长按识别二维码查看原文**

  <https://github.com/nodejs/node/pull/67779>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c71189cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwoCsBgEEBAgVHoliaHehRme2y0TtiaouMcbq7x4m2pA3iafurRPQWBmqderrMaDfRVKeib89gwq4WfrGuuICSUefKQsexND8e8icgg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Node 主分支现已使用 Ada v4.1，这是 `URL` 背后的 URL 解析器明显更快的一个版本。

  **长按识别二维码查看原文**

  <https://github.com/nodejs/node/pull/67624>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ae4dec79&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfx2x60iaLJ4Z2Dib2ZEx0XU0XQuu5HvwceG4lAZrraRktPu0dNDRKZwY10gwyGXRK9xTsg4zJTpmCSBqd6icNmftDnIWJuC5M1tME%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🤖 Vercel 的 eve（我们在六月介绍过的 Next.js 风格智能体框架）已达 v1.0。它的理念是让你「拥有」自己构建智能体所用的 harness。

  **长按识别二维码查看原文**

  <https://vercel.com/eve>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d9db2b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxPXGsx0jylRYibVa0g7jm8GoavD5pgicXFc9wUylmIkccKCFMX0Qp9h61TG3ibRG0XiaeLE5z0lUKHPWG44jLZgNVeHgdibOVHD8ic4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🇺🇸 CascadiaJS 2027 将于明年六月在西雅图举办，其 CFP 开放至 1 月 10 日（有意思的是，你甚至可以通过一个 MCP 服务器来提交演讲）。

  **长按识别二维码查看原文**

  <https://cascadiajs.com/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a93a36a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxlWwHK0sheiaLS9AQrU9t4vNHSQ41qm2XRaOI03BaFqj3GZHaozOKtTV8mQY8apJCzZM7pP8OBJxpKQ7JoFVTldQKpaUSgyyjo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**我如何让 monorepo 对智能体更友好，从而一周修复了 55 个 bug** — Inkdrop 是一款基于 Electron 的优秀笔记应用，我用了它很多年，所以看到它的作者把它重塑得便于自己的智能体参与开发，还是很有意思。功能目录、严格的 lint 规则与新增测试带来了额外的约束力，暴露出一批长期潜藏的 bug。Takuya Matsuyam

**长按识别二维码查看原文**

<https://www.devas.life/how-i-fixed-55-bugs-in-a-week-by-making-my-monorepo-more-agent-friendly/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf46a130&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfx5tZFcTODyDqLCRrVkVZNGJp0DJ8rI6ZOkIpAYFjqPuicF2v9icicnsibpjvCZObLPTXjuGoaXu9UiaGqvf4VmmichzlicvxpR4KG1Z0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**智能体真的更擅长 TypeScript 吗？** — 人们常说类型能让编码智能体写出更好的代码，但 Evil Martians 在三个公开基准上发现，智能体解决同等难度的 JavaScript 问题的比例，至少与 TypeScript 问题相当。Irina Nazarova (Evil Martians)

**长按识别二维码查看原文**

<https://evilmartians.com/chronicles/type-errors-cost-our-coding-agents-under-one-percent-of-their-time>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1de66b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwnCB8Ud9aEzbHWic4Yw8as2Svol0Mia3eiay7iaib2afAfJse3M60wkZ4QfzLTcgNV0qwudfAP0vic1o1TIIEekam3iabhwibPqJImuyI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **按 MIME Base64 解码速度给语言与运行时排名** —— Node、Bun 与 Deno 都排在前列，很大程度上要归功于 Daniel 的 simdutf。Daniel Lemire

**长按识别二维码查看原文**

<https://lemire.me/blog/2026/11/20/decoding-base64-email-attachments/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=88f2c201&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxhafux0PngdpsYPT6nbtIDjeib4mZOmoicCjbicqeiaD61K2nrqUbrFmzKPMEoQmkK6Cx9tfbUroDdwyC0icw6qibUBAu6tUQ8cXCXI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **在生产环境中的 NestJS 应用里定位内存泄漏**Kamil Mysliwiec

**长按识别二维码查看原文**

<https://dev.to/nestjs/finding-a-memory-leak-in-a-nestjs-app-in-production-48km>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9e9aa9d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzleHwID1VFuUNxeU1JRibB9wOAYqApGaIg1SMOuTicQPmmnY2ExLibbWiaayibTsHWLwnl3V9ItOndVI7Eibcd0iaZW23IcMUulSlWIw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **重构 Fastify 应用以支持测试与增长的 5 个步骤**Liran Tal

**长按识别二维码查看原文**

<https://lirantal.com/blog/refactor-fastify-app-testing-growth>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d55acfcf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz7h3qC8ofZdpB4413XKeshaXvlGS4qXhboZnFnbPxrHqEwwE92HDNmHW9h2PdOxA2OPtAy7Tico1yfK9B5yTg2jN1MR7WEYiaJw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=372606eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfwzgaicsxCMUPFPuVDLI1d7k22eOpRAZia0fIlv7eNZ1B8uJFPf2qXojn7utsrRm2kia8WwHN2LibmjicZbz92iaubn4em8MD4sDD3cA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Jimp v2：纯 JavaScript 的图像处理** —— 这是我们见过最令人赏心悦目的主页之一！Jimp 是一个在 Node 或浏览器中处理图像的库，没有任何原生依赖。沉寂了几年之后，v2.0、v2.1 与 v2.2 本周接连发布，修复了长期存在的小毛病，并加入了绘图 API。想先试试的话还有一个 在线试玩场。Jimp

**长按识别二维码查看原文**

<https://jimp-dev.github.io/jimp/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c2ed2f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzVKxkrEF4QQEJIScq05RnWJcAEWfUg3zXeXxfnicenXB4HfrR8jicN6ovhU79BJsgcDEFngASdfcgrZQAqhYUibZibIicndLibEzicWg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 如果你想要更小的替代品，ImageScript v4.0 与 Jimp 不同，它用纯 TypeScript 就能读写 WebP、AVIF 与 JPEG XL，无需 WASM。

**长按识别二维码查看原文**

<https://github.com/imagescript/ImageScript/releases/tag/v4.0.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=184752ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwNynZ2B5AC9ZZXiablZQvraSobayHrtTd4n2OSdRM8dncnh3oDYBrLgCJ2HiayiavR0Wa8KlGG0ia87HlMibbsZEeahibHica0NqDuhY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Stricli 重新登场：彭博社的类型安全 CLI 框架** —— 彭博用 Stricli 构建其内部命令行工具。除了类型的一等公民支持（这会进一步驱动自动生成的帮助与错误信息），你的命令代码还可以被懒加载以提升效率。Michael Molisani and Jeff Posnick (Bloomberg)

**长按识别二维码查看原文**

<https://bloomberg.github.io/js-blog/post/reintroducing-stricli/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3d90fdb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxzvtKFfvLnkIwFRr3qHRxEFmn0WGCNwwQ0qxMxQ8uia83IXEqboqxpFDFAqzeKHawN4tae0Gn4NA2gvR3cZ2lIzc4buwMyEvPs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**binary-parser v3.0：以声明式的方式为二进制数据构建解析器** —— 通过链式调用 `.uint16be()`、`.bit4()` 这样的方法来描述一种二进制格式，你就能得到一个与手写解析器一样快的解析器。这里有一些示例，涵盖 ELF、TCP、tar 等格式。Keichi Takahashi

**长按识别二维码查看原文**

<https://github.com/keichi/binary-parser>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=802ee245&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwVMU8FyljqUtDyJEbibs9PlR1icqbtlOEppbcthrUlicEB9kEClECzgl0OQSZgqu77RV0Ow1nrg1HmK9b4pse4IicTHGARh8l4K3Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

**版本发布：**

* **Node.js v27.0 Alpha 0.2** —— 除了把内置的 `node:sqlite` 模块标记为稳定之外，本次 alpha 还包含其他改进。
* **Flatbush v4.9** —— 一种针对二维点与矩形的快速静态空间索引方案。索引性能现已提升至多 2.7 倍，在大规模输入下尤为明显。
* **memoize-one v7.0** —— 一款只缓存最近一次参数结果的 memoization 库。
* **DOMPurify v3.5** —— 快速的 HTML、MathML 与 SVG XSS 消毒器，可配合 jsdom 在服务端使用。
* **ioredis v6.1** —— 备受欢迎的、注重性能的 Redis 客户端。
* **Awilix v14.0** —— Node 的依赖注入容器。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=16ead933&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550719%26idx%3D1%26sn%3D4a855b24c93ef3dfbd55145ff2ebedfa)

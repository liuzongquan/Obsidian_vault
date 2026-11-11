---
title: "JavaScript 中文周刊 #261 - X 重写 Web 应用与 Parcel v3 的 Rust 之路"
source: "印记中文"
category: "综合"
score: 62
published: "2026-11-11T11:10:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550530&idx=1&sn=75e3c0a15216ab2b48584bfa72102b20"
tags: ["Parcel v3", "Rust重写", "JavaScript周刊"]
---

# JavaScript 中文周刊 #261 - X 重写 Web 应用与 Parcel v3 的 Rust 之路

JavaScript中文周刊第261期，涵盖X用React/Vite/Fastify重建Web应用、Parcel v3用Rust重写冷构建快百倍、多线程JS路线等。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550530&idx=1&sn=75e3c0a15216ab2b48584bfa72102b20)

## 内容

原创 印记中文团队 2026-11-11 11:10 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e20db73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxcV9GCNZnwDCDaGIYt8bbib0ZjvWZMotmP79IkXQospHunadmp3UHFXV2vkLUvgh1MF1y5dEmibm8R3fIUXrHayOwffuqz4osrE%2F0%3Fwx_fmt%3Djpeg)

本期看点：X 用 React、Vite 与 Fastify 把三台服务器合并成一个应用，并公开了流式架构与「数百个小 JS 文件拖慢启动」的踩坑过程；Parcel v3 Alpha 以 Rust 从头重写，冷构建号称快上百倍；前 TC39 代表 Erik Arvidsson 探索了三条多线程 JavaScript 路线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ee21fcc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfwomANGXP3ib89SCo84SVKe6Bgkky1icfgeZicfTtZsPCcwwdsyibKT6aciaB4ZiaW4fuxwBqc5TT8oBupic9ibaSjI2UptYLqcU2rvks4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：X 用 React、Vite 与 Fastify 把三台服务器合并成一个应用，并公开了流式架构与「数百个小 JS 文件拖慢启动」的踩坑过程；Parcel v3 Alpha 以 Rust 从头重写，冷构建号称快上百倍；前 TC39 代表 Erik Arvidsson 探索了三条多线程 JavaScript 路线；Node.js v27 Alpha 带来 V8 v15.6 的新特性，以及 Playwright、Storybook 等十余项版本发布与生态速递。

> 编辑：TimLi

🔥 本周热点

**X 如何从零重建它的 Web 应用** — X 正在用基于 React、Vite 与 Fastify 的单一应用，替换掉原来的三台服务器。Yagiz——因在 Node 上的性能优化工作而闻名——解读了其背后的流式架构，以及他们不得不解决的种种瓶颈，比如数百个细碎的 JavaScript 文件是如何拖慢启动速度的。Yagiz Nizipli（X 工程博客）

**长按识别二维码查看原文**

<https://blog.x.com/en/engineering/rebuilding-the-global-town-square-from-scratch>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ccd88caa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxLRjmpeYE5yLChKNicwriatPVdQ0OEU28Ec0EHAtKNUyNY06yghgTrTbqdwTa0m0sfoO9aFGYbcKKhRR5wLN9jB5dk77EKnrxr8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Parcel v3 Alpha：用 Rust 重写的打包器** — 这款广受欢迎的打包器从零开始用 Rust 重写，团队称在对 React Spectrum 做冷构建时，比 Parcel v2 快至多 100 倍。它以独立二进制形式运行，不再依赖 Node，并支持用 Rust、Go 或 Swift 编写的原生插件，而 JavaScript 插件则跑在内嵌的 QuickJS 运行时上。Parcel 团队

**长按识别二维码查看原文**

<https://v3.parceljs.org/blog/v3-alpha/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fed1987&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzWPtf7Mnsc1CL7tSE47QLFzVDIE8WgwMKNibrYywgcV2ic6GWbXeF5GEiajFvtQ1CgXojX7kf9nScJdvTAzcTn5hMLn5vZ90l2gM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* 📊 State of JavaScript 2026 调查现已开放。分享你使用并喜欢的功能、库与工具，同时也能发现一些新东西。结果公布后我们会第一时间与大家分享。

  **长按识别二维码查看原文**

  <https://survey.devographics.com/en-US/survey/state-of-js/2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cb8f130d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwibJyqNUicFfmDIyzl0fjfvb3z9gVGyYsvGh6UBzbl0ACibx3dp6gwkXvcvTuqcFUWnwUQV6umXicNNxZkibNHqnv7neoVEXHtIP7k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* TypeScript v7 那套由 Go 驱动的编译器，现在有了实验性的 WebAssembly 构建，并已支撑起早期的 TypeScript Playground v2。

  **长按识别二维码查看原文**

  <https://github.com/microsoft/TypeScript/pull/64174>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cdfa7dd2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy5ibxFea9wIg3rbBSSjmSoTIeekdofDEhRRq4j0UDLpfQWsqJX92DRgibpONdyWWhLicez1wiay1YdgdaXibtD54jJ3gXy9BCl2Jcw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* ESLint 现已正式支持 lint shell 脚本，`@eslint/shell` 插件为 Bash、sh 与 mksh 带来了类似 ShellCheck 的规则。

  **长按识别二维码查看原文**

  <https://eslint.org/blog/2026/11/eslint-shell-plugin-announcement/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9e0d7e9e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfx37QuQbzbI24oaQgT1U8R0QARQibUyuHM002cW08cQ1kBmlZ79ZgWS3uO81K8aW9fibUEdQesPLR2fpvyBqDNtM8mBkvjZiaDfbw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=538af946&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfzMKJOA1KgiazLm1FDhXyXCD4zmEOicbnEPkewjNdIiaM3nCYYnTCU5wRMR0YyEgS9vVASYzqtucNBO7U1Q0f8smUanbyYsmKYTro%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**多线程 JavaScript 实验** — 如果线程可以直接共享对象，JavaScript 会变成什么样？前 TC39 代表 Erik Arvidsson 探索了三条路线：在 Porffor 的一个分支里、作为一个带所有权检查器的 TypeScript 库，以及作为 TC39 structs 提案的一种实现。每条路线都配有可以上手试玩的 playground。Erik Arvidsson

**长按识别二维码查看原文**

<https://blog.arv.tools/archives/2026/11/02/18.35.20/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2c3bdcb3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyxpeBiaFzBCO2J9ANPHJpUwb1dKXUPAmTJBrAfYNFKVyicFlLYmgJuX86rruVfIaoaFNzVxicjdhGUhIpcosoibVBIm2O7S1ibYDtc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**V8 v14.6 到 v15.6 之间的 JavaScript 新特性** — 最近以 alpha 形式发布的 Node.js v27 构建于 V8 v15.6 之上，Joyee 为大家梳理了这对开发者意味着什么，包括 `Math.sumPrecise`、新的迭代器方法，以及排序、日期与 Promise 上的一些行为变化，均附有示例代码。Joyee Cheung

**长按识别二维码查看原文**

<https://nodejs.org/en/blog/announcements/notable-v8-changes-from-node-js-26-to-27-alpha>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b54f6895&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwM5NavGl8H3Q1Bt2OWphia0sef8wY9YRTMFR62S2loeVibUQyMVW0Tdy7PgEVicpuvSG6OUbjXibWX5vATbaRJB0VgpdO3sdChzVQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**用 three.js 铺开液体** — 技术拆解一个最初为某化妆品网站打造的「液体铺展」效果。页面内的 demo 玩起来很有意思，如果你想做出类似涂鸦的效果，这篇值得一读。Misaki Nakano

**长按识别二维码查看原文**

<https://mofu-dev.com/en/blog/fluid-foundation/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e976a12&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfw148rf9mwbdugpQCRcEpNsMc2qB1eE48wAEpJwNrncZrFjfYK4EZQsNpDIJcAnuqjot0BhroHFr0VtV4MSj5YuXfHF5S8IS8M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**让 Facebook 遗弃的 JavaScript 优化器复活** — Prettier 的作者 James Long 让智能体参与复活了 Prepack——Facebook 试图通过预先运行 JavaScript 来让代码跑得更快的尝试。这里有一个实验性 demo，展示了它在一个 React 示例应用上的收益。James Long

**长按识别二维码查看原文**

<https://jamesbox.exe.xyz/artifacts/prepack-revived/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=023b34cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzJ1lm9ngmRLiaK2xehRUf8icARX3xicKRicuW3d260E06QOxtb4ibiaZIcqm9QfpibrJ882URqiapXbCcTfO8QnGl2Gqar9GrNI2mH1og%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Yavashark：连续 950 天打造一款 JavaScript 引擎** — 一位独立开发者的进展报告：他正在用 Rust 构建一款引擎，目前已通过约 82% 的 test262 测试，并能服务端渲染 React 应用。这里有一个 playground 可以亲自上手。Sharktheone

**长按识别二维码查看原文**

<https://yavashark.dev/blog/announcing-yavashark/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b525f375&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxMqV1yrfPEHHRJiaHDwIcxic08uSibO33eGO4L5tibCj9ubtmQibIWje54jALdvowLia7635ZRTOda3B1dzaG1jS2BNEIrmeN47LbII%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **第五种对象形状让同一个循环慢了一倍** —— 实战演示 V8 的隐藏类与内联缓存是如何起作用的。Mohsen Fallahnejad

**长按识别二维码查看原文**

<https://bitlyst.blog/p/v8-hidden-classes-inline-cache>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6b75a15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzzW0GOyzNSYic1j50lrgaggK2ibiaW31ZEStjWibI2qABE9EgZ6sxKdVJ0nQmVBxKy5OuticZVdkfUSaiaHKSR0Ez9GCuCKvF0icS3Eo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📺 **ReactiveScript：早期发现** —— Solid 的作者带来一场长篇直播，介绍他实验性的响应式 UI 语言 ReactiveScript，这个项目他在 2021 年就曾分享过。Ryan Carniato

**长按识别二维码查看原文**

<https://www.youtube.com/watch?v=J3PGI4yqta4>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94fbece5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzhGVC9DtgDjwia8hcDkyicQDxvicy1VOBu957icNkFRzpljF3YE7wcmUQY4aXwwoib1v0icKrkBMw4C0iaqdAlhXicWEBicEVKWibPfJbQM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=306c258a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfy4CbBEsQNxLC5WAM50YWNLrF9r4P3iaGHl8uKD3QKXe9cUNhG47lFddXdnKVYcoym8F1vlhpW8FiawhyPzia8LVUYVdiacWibE8CBA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**EmbedPDF v3.0：适用于任意 JavaScript 应用的 PDF 阅读器** — 一款开源的 PDF 阅读器，支持原生 JavaScript、React、Vue、Svelte 与 Angular。这次 v3 重写提供了开箱即用的阅读器、可自定义 UI 的无头组件，以及一个独立的 PDF 引擎。可以先试玩 demo。EmbedPDF

**长按识别二维码查看原文**

<https://www.embedpdf.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=31c06348&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxSIia4ia3jOS9icOLpS4F9FPvmpyicWCHHgBibAiaMGjNw3fl0VFfVXsicKz58fugrRBSVeq5oK5Zp93Dhl6wCiafqiaZjnmVAaj8Nf4Oc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**chrome-capture：以 60–120fps 把 Chrome 标签页录成 MP4 文件** — 我们已经三年没提过 Paul Irish 了（他曾是 JavaScript Weekly 的常客！），而他带着一款精巧紧凑的小工具回归：可以用 `npx` 运行，以高质量录制 Chrome 标签页，**而且包含音频**。Paul Irish

**长按识别二维码查看原文**

<https://github.com/paulirish/chrome-capture>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06ede0a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzxZ9hSaTZ8iaaNeMkVwvITd8yu2micH2IGYWDVclu0HwKVicPbqZlSGNAFZd21C1wwG3pnHiaqj39MicI06W42uTA7h9D7AISoKia40%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Text.js：直接渲染在浏览器控制台里的 React 应用** — 真的假的？一个 React v19 框架，它的「屏幕」就是 DevTools 控制台，带有路由、键盘输入、布局原语与 ASCII 字体。打开首页的控制台就能体验，如果心痒，可以试试 `bunx create-text-app`。GitHub 仓库。Anomaly

**长按识别二维码查看原文**

<https://textjs.org/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=38481cfb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy0iaqCTKzclYAYSMTSe1f2ibnoP0KeRPAibc1kkXeCE1Ks6omkia4MiaUlf74HFSPXuILahv3iaxlZbic9aRwiaSiboaQVyzRdNwLXNSQc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Jeasx v3.0：服务端渲染的 JSX，如今支持流式输出** — 一个极简框架，把 JSX 纯粹当作服务端模板语言（不用 React，也不做水合），构建在 Fastify 与 esbuild 之上。v3 能在异步组件仍在加载时就流式输出页面，渲染速度约快一倍。在线示例。Jeasx

**长按识别二维码查看原文**

<https://www.jeasx.dev/news>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32ee0e01&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzico3RQvueniayI8IgmhLHGz2uXYHA2ID03zahohxfxSQiclibKdxCeQIGibonYN1fYHfw3aaxnKe0enxUbI0U4SY2X59SWqaIZfA4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ca1f687&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfyxV4LCKAv3d7tq56ibqSoqmQnFJibBnmJGqxzyadGWgHAmXMgInvYLnVrjA0hdVbwiawEHKb7S2j2Br9ia4nXlCWa0nOBibaQbDicFU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

* 📺 最近挺喜欢 Arjay McCandless 的 YouTube 频道，他一直在用各种技术栈把 VPS 的性能榨干（而且常常对结果感到意外）。这次他对比了 22 种 JavaScript 运行时与框架的组合，看看它们各自能扛住多少用户！

  **长按识别二维码查看原文**

  <https://www.youtube.com/watch?v=zDw_DxM5GlI>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3e49b74&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyS6ichwOX9NXLvqRXHgiaicxPJ6YjZoUhPepSbLoZ1vibAL2ZNoNeMFw6q95JpZaARAMmcBYUbA1ytdGPvmqKLlibqTtnrm1wTMaiaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🌙 Safari v27.3 beta 引入了自适应深色模式，这是一项需要主动开启的功能，能自动把没有自带深色主题的浅色网站调暗。

  **长按识别二维码查看原文**

  <https://webkit.org/blog/18541/introducing-adaptive-dark-mode/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e16dea03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzwEeLOLNKT8hBVZSy31DcEqbpQtvM21WUjdGvD6Qpb2iadlcBLEI8zB7EiatUNmQJEOia7aD79SsyxRULvQt80pK3Vrf1QXBxOaE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🎨 three.js 的作者 mrdoob 正在为 Codevember 每天发布视觉实验，并附上在线 demo 与源码。

  **长按识别二维码查看原文**

  <https://github.com/mrdoob/codevember-2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35732f5f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwF7xUVUlH4FrCM1uEW6aib6JVqdNjqicmHATibjTl600sLjI6K31ZQLq53XEK5rh9Tavibu24JD1micXaPUp5Ef9EicibYLLM6n1xABo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 💰 Cloudflare 已经发放了 Vite 生态基金的首笔 301,300 美元，这笔总额 100 万美元的基金源于 VoidZero 加入时 Cloudflare 的承诺，覆盖了 44 个项目与维护者，其中包括 e18e。

  **长按识别二维码查看原文**

  <https://blog.cloudflare.com/launching-vite-ecosystem-fund/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c890e8a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzoqYAFQWucXlozyicFzwxLzjCREjutc5zdqBKQfCO0yBmZK23WnYictvUmnS5ia0ucwamENmKLeedz9TWaW0dSUp2bA4E0R7DguA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Playwright v1.65** —— 这款浏览器测试工具的测试运行器现在可以在 Bun 下运行，另外还有一个全新的失败报告器。
* **Storybook v11 Beta** —— 这个 UI 组件工坊变得更「智能体友好」了：官方 skills、Claude/Codex 插件、无头 CLI 工具，以及更多。
* **Vite v8.3.7 / v8.2.5 / v8.1.7 / v7.3.8 / v6.4.6** —— Vite 披露了一个严重的远程代码执行漏洞，影响那些通过 `--host` 或 `server.host` 暴露到网络上的 **开发服务器**，请尽快升级到上述版本。
* **Next.js v16.4.5 / v15.5.29** —— 修复了七个安全问题，其中包括一个高危的跨租户缓存泄露漏洞。
* **Node.js v26.x / v24.x / v22.x** —— 面向这三条版本线的安全版本将于明天（或稍晚）发布。
* **Rolldown v1.3** —— 这款基于 Rust 的打包器新增了对 import attributes 的实验性支持，同时有一些需要注意的破坏性变更。
* **jsdom v31.0** —— 这套纯 JS 实现的 DOM/HTML 标准新增了 CSS 引擎，并切换到基于 Skia 的 canvas 后端。
* **Remix v3.2** —— 这个全栈框架新增了基于 nonce 的内容安全策略（CSP）中间件。
* **Wiki.js v3.3** —— 一款开源、由 JavaScript 与 Node.js 驱动的 wiki 应用。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2a63701d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550530%26idx%3D1%26sn%3D75e3c0a15216ab2b48584bfa72102b20)

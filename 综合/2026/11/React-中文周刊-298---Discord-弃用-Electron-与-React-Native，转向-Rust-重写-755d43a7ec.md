---
title: "React 中文周刊 #298 - Discord 弃用 Electron 与 React Native，转向 Rust 重写"
source: "印记中文"
category: "综合"
score: 68
published: "2026-11-08T12:23:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550502&idx=1&sn=af224a6610d8d29eca02cc5a8bb15c32"
tags: ["Discord", "Rust重写", "弃用Electron"]
---

# React 中文周刊 #298 - Discord 弃用 Electron 与 React Native，转向 Rust 重写

React中文周刊#298报道Discord弃用Electron与React Native，改用Rust重写桌面与移动端。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550502&idx=1&sn=af224a6610d8d29eca02cc5a8bb15c32)

## 内容

原创 印记中文团队 2026-11-08 12:23 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2753e51d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfyp0dlCenaLibiaEzcB2cxKqUVa1Nib3MAl3ZGMkySnZzOpiaJIB1icDrdNHut4Nn7yBu10FiaH4Nh96lZ1UEDttsLicpzjzqERPEdVb0%2F0%3Fwx_fmt%3Djpeg)

本期看点：Discord 宣布弃用 Electron 与 React Native，用 Rust 重写桌面端与移动端；Redux Toolkit 公布 v2.x 与 3.0 路线图，3.0 将转为纯 ESM 并带来破坏性变更；Parcel 3 Alpha 以 Rust 重建内核并内置 React Compiler、Tailwind 与 RSC

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=128f9862&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfwIzVobEzBy4ZLN8hHd8TGOHyWm5NxVFbNP9opRM2ILkhvFV623NiaXk9xZRiaLQ1Ph7tNic1NfLJApjz6vlIfEbicXd1e2exgubiaU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Discord 宣布弃用 Electron 与 React Native，用 Rust 重写桌面端与移动端；Redux Toolkit 公布 v2.x 与 3.0 路线图，RTK 3.0 将转为纯 ESM 并带来「React 19 级别」的破坏性变更；Parcel 3 Alpha 以 Rust 重建内核并内置 React Compiler、Tailwind 与 RSC；Next.js 试验用 Go 编写 Route Handlers；以及亚马逊基于 React Native 的 Vega OS 2.0 与 5 项版本发布。

> 编辑：TimLi

🔥 本周热点

**Discord 弃用 Electron 与 React Native，转向 Rust 重写** —— Discord 是 React Native 最广为人知的用户之一，如今却选择离开。其 CTO 𝕏 展示了用 GPUI 构建的 Rust 桌面客户端，仅占用 290MB 内存；移动端则保留原生 UI，与桌面端共享同一份 Rust 代码。Tom Warren (The Verge)

**长按识别二维码查看原文**

<https://www.theverge.com/news/1027379/discord-ditching-electron-web-app>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f5b8a76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwZWX0Mam9xH17Q2SFLeR80yBfzCD3NZ6nfg0M6mic5FKNI0PmggYW8IGhiaqVVx4WAzZCaxMIethodn8JpvicCsL07ZrXqc5QG50%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

就在这次公布前不久，Software Mansion 采访了 Discord 的 Chas Jhin，聊聊在 Discord 这样的规模下 React Native 开发究竟是怎样的，还聊到了一个意味深长的标题——《也许 React Native 是不可能的》。

**长按识别二维码查看原文**

<https://www.youtube.com/watch?v=NYOM5ujWI9Y>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c02e8bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzf9siaY9QAn9Qiank7MGeLx6qwGfaOcuNO5qA8wiajZAu79SFVcfqm5KEgs10ex5kxdlWolGdVg910MicEMn9vQgbOIs7JVWGDX6U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Redux Toolkit v2.x 与 3.0 的路线图** —— Mark Erikson 梳理出了 Redux 的路线图（还附上了一段生动的历史回顾），RTK 3.0 预计会在六到八个月内发布，届时将转为纯 ESM，并带来「React 19 级别」的破坏性变更。不过一连串 2.x 版本会先把地基打好，本周就从 2.14 开始。Mark Erikson

**长按识别二维码查看原文**

<https://github.com/reduxjs/redux-toolkit/discussions/5536>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60a73b10&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyYSFU4mZBY5GXmcPf4fjSCS13KSR5ib1YBYicXS1nHh6iagwn3ibp7aFXOvfI6PLdApYn55PajEIjKPYYlsevCh79eD4icuQ9ZZhPs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Next.js 正在试验用 Go 编写 Route Handlers** —— 一个已合并的实验性 PR 允许 App Router 的路由是一个导出 `GET` 等方法的 `route.go` 文件，由 Turbopack 编译，运行在受监管的 Go worker 中。Tim 说 Rust 之后也可能走上同一条路。Tim Neutkens (Vercel)

**长按识别二维码查看原文**

<https://github.com/vercel/next.js/pull/100130>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d10c0b9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxM4SYLMJeuJWibp7XfAb112zuJhiaeeoksrR2gnSicHIDIJBt6Ub4BAa9WDc5WeMShicXAeDpTJaP8vssWC0FeZwdpAAw4ukcv55k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**深入理解 React 内部机制** —— 一个共七部分、基于源码的 React 内部机制导览；难得的是，它先从服务端讲起，再深入到 fiber、lane 与 commit 阶段。Alexandre Trotel

**长按识别二维码查看原文**

<https://www.alexandretrotel.org/articles/understanding-react-internals>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8920f04c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzviamguY0UmtD4lQReEtZZBwG9DOULGmvhTAbsPAcaic0b1E9jWl1qGUqCXJqTgCqT1jErMfoetDpkvgFgMKqXldDwZk3HhK1tQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**亚马逊基于 React Native 的 Vega OS 迎来 2.0** —— 驱动新一代 Fire TV 设备的 React Native 系统 Vega 正式走出 beta。SDK 2.0 将应用从 RN 0.72 升级到 0.83，并引入了 React Compiler 与 Hermes v1。发布说明比公告本身更详细。Barak Schlosser (Amazon)

**长按识别二维码查看原文**

<https://developer.amazon.com/apps-and-games/blogs/2026/10/vega-2-0-sdk-launch>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60b0b875&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzcPgeYialwnHrgkfpJZyaOY18PMWDqrhaktdHIiadCFKPA0HicBklCZBIRQrOsb9Kj0vicKnMnNf2hFYm2XlNKeBqa1jbz9ibAzEwM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* ⚠️ 请按情况升级到 Next.js 16.4.5 或 15.5.29：十一月的安全版本修复了七个安全公告，其中多数是 Cache Components 的 bug，这篇文章值得一读。

  **长按识别二维码查看原文**

  <https://nextjs.org/blog/november-2026-security-release>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d10ef0e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyu43O4Pqf3icmU9QTwMaic8yUmvNH11JeS16AgibVqVQ0kekr5PoH7rXXI6vCmbEH4XricRGAR7uuY4RnHy2vRAKpW9nsOialNnIPw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🤖 TanStack Query 维护者 Dominik Dorfmeister 表示，只有当「垃圾 PR」不再涌来、不再占用他的时间后，Query v6 的开发才能启动，这也引出了一场关于 AI 生成的贡献对维护者有何影响的讨论。

  **长按识别二维码查看原文**

  <https://bsky.app/profile/tkdodo.eu/post/3mzdpknm7x227>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=be382f93&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwDLBHFpgXNl2dXqB2J1PhMXx9HvaTjay6cO2qGDbib5UyDXsR9udeJv9ZK2r5Yhu0NGaibibObfhIkIQ8vryd4NmA2QS1CKXgMdw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Vercel 正在把 Next.js 的 Data Cache 合并进 Runtime Cache，配额更大，但……读取与写入都改成了按量计费。Hobby 团队将在 11 月 29 日迁移，请核对日期与价格。

  **长按识别二维码查看原文**

  <https://vercel.com/blog/simplifying-runtime-caching-on-vercel>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c95bec30&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzrr3ebgybWvZJTqsEElNWMjbIR7h7L0eEgPlOcKsNIaZHoUvUQhUpS3vxkkavcd5WHlMHnoiaPiaD3Bn8G2uI0Z0zwpkgt0qu7w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Vercel 的构建现在也会拦截已知恶意的 npm 包版本，在安装前后均会检查，所有套餐都适用，无需额外配置。

  **长按识别二维码查看原文**

  <https://vercel.com/changelog/blocking-malicious-npm-packages-before-and-during-installation>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6172d3cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwh2Y1rw2VOqKX2slhicXBcSXH7ed7icshXghMXtmUvFNrsuxL4YtBBVDLpxueib4ZDNkgbk9ziaxHicBWY248oiaadmepUuD8cLmSSA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **我们为什么终于离开 Next.js 转向 TanStack Start** —— 两个 Next.js 16.3 版本在生产环境中的内存泄漏是最后的导火索。Harrison Milbradt

**长按识别二维码查看原文**

<https://harrisonmilbradt.com/writing/nextjs-to-tanstack-start>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13659ae1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfweCw3Xg7lHssviaoSaR8H50GrLNBapV0Wr35ibQgf3QDmVTnqTrdNeiaICaB4TC69mKziaoAdlgDiaicKAJhypEfUtkNA8ibJ6cY1UY0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **可写的派生状态：别再同步状态了** —— 用 `clientData ?? serverData` 代替那个会在重新拉取数据时抹掉用户输入的 `useEffect`。Corbin Crutchley

**长按识别二维码查看原文**

<https://playfulprogramming.com/posts/writable-derived-state/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=acb41081&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyHZO75WN3mygHBec7icibd1sVPmqF2LhLDrI2lU6SoNt5Z1vt0kmpxNawZ4g6ricG6Ze0u0Okulic9Z54MtE7Tmwm5swY0E1Xl3p4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c00eb95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzMSpFicKJNj7IxO8CRA5VddiaUCKVjxLvrpicGOpib2qUzDybq3XmPiaMIZnGzyDfYxLQufYXW5RwLPq8diaibSiawSpNFuribuuNaxibics%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Skullet：从你的组件中测量出骨架屏加载状态** —— 喂给它示例数据，它会隐形地渲染你的真实组件、测量一切，并画出相匹配的骨架屏，从而在数据到达时减少布局偏移。文档里的「工作原理」章节讲清了这项技术。Lochie Axon

**长按识别二维码查看原文**

<https://skullet.lochie.me/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48868132&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxZTszoUzh4TFWCMgyA3WPBLhaRiadJPicDWSSXqq2xE605kjPk7DFI0cVTcVnXZHDC4R3keqQdGWnhNibecOyf36fqNKsjciazTrA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Parcel 3 Alpha：Rust 重写，内置 React Compiler、Tailwind 与 RSC** —— Parcel 的核心现在是一个 Rust 二进制文件，不再依赖 Node，团队称冷启动构建比 v2 快最多 100 倍。React Compiler（可选开启）、Tailwind 与 MDX 均已内置，RSC 支持处于 beta。Devon Govett (Parcel)

**长按识别二维码查看原文**

<https://v3.parceljs.org/blog/v3-alpha/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5da1ff2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwl68lfBxDseDxZt3VHeiaej7n6jZOUEKPVmUziaWTGG5ltqpFRuic1Zw7MWmgWGzMwH1aPbNJQ4nIu5PnicwVfqSkyrusRkkV79iaA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🤖 **Reticle：让编码代理对着运行中的应用验证自己的改动** —— 一个仅用于开发的 SDK 与 MCP 服务器，让编码代理驱动你正在运行的应用，检查网络请求、应用状态与控制台活动，并返回「通过 / 失败 / 无法判断」的结论，以及需要修复的地方。Reticle Labs

**长按识别二维码查看原文**

<https://github.com/reticlehq/reticle>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc33e25f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy3l21EJyj3WiaRFibHwqTFXdHv6iaiaYbjRibukic7nVhmH3qTCN4jDZpLdw45L5ufOqs0XHE6fTCyYGcgAu3OjmAwmKbaYLeZw5xDM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=07f2b178&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfywaAkzusNquPLjywarCvgVxYXnmibFbXCHuHxXKrO8yuRFTyo9E38EpLZahcwpNniaK9ca90z3Af1xbicG5BSCFicpDEUzZWszS5c%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**react-resizable-panels 新增 VS Code 风格的 `Workspace` 组件** —— Brian Vaughn 这套广受欢迎的面板库现在支持可停靠的标签页，可以拖拽以拆分或合并面板；移动过的标签页会保留状态，而不是被重新挂载。这里有在线演示。Brian Vaughn

**长按识别二维码查看原文**

<https://github.com/bvaughn/react-resizable-panels/releases/tag/4.16.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ee62804&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwxx48aopkDicmYcFpCVzS7wJNoA9IKDhQEuIBMyqXaM8CEjpSvCVaWkDsSve6UciafHeFnmdia12hicbb1vhL6OsbiapEWoatiaRj10%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

* James Long 正在让 **Prepack** 复活，这是 Facebook 当年放弃的 JavaScript 部分求值器。有一个 React 演示，同一个假站点会用三种方式做服务端渲染：由 React 渲染、由 Prepack 的产物渲染（基本等于「编译」掉 React），以及两者混合，并给出渲染耗时对比。

  **长按识别二维码查看原文**

  <https://jamesbox.exe.xyz/artifacts/prepack-revived/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=87cb4f5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwkDGZn3vpnYNrG2xd9PIxkmTmrhvZLk1e4WcYBauC0T4pBFyiav7MLUkKkdYUrjAibRBy7AgiblOibjyp75PDJU48R0QdqGabxjl0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Node.js 27 **Alpha** 发布了，这是首个采用 Node 新发布流程的版本（在新的流程里，一个版本会先在 'alpha' 停留六个月，之后才进入 **Current**），同时 Node 26 已成为新的 LTS 版本线。

  **长按识别二维码查看原文**

  <https://nodejs.org/en/blog/release/v27.0.0-alpha.0.0.0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=36c20bf0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfztdeaAnZ1nibqNjSHg8BgF92k1nypaCZTMHRkicSvuD28zn7WBD4yBkWa7qgsUjPibSfZ2GNGDfMQdMS1AAWOVn1ibFu52jH7sAjI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Chrome 157 本周推送，其中 HTML-in-Canvas 已转正，提供了一种把真实 DOM 元素绘制到 2D、WebGL 与 WebGPU 画布上的方式。这些演示相当惊艳。

  **长按识别二维码查看原文**

  <https://developer.chrome.com/blog/html-in-canvas>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61095e6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyY12uBHjibgWMUg2ic4kXhoTqwSIsEcqsTiaExyxDIwHNHOZ7K1YlQKiaeSsLSiafictFIdTZ93Q6zbKYp5wVbQKNZ6Hxp67UnhPxdA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Vercel 发布了 Geist Serif，一款新的衬线字体，与 Geist Sans 共享度量，因此两者可以干净地混排。它尚未上架 Google Fonts，但 `geist` npm 包已经包含它。

  **长按识别二维码查看原文**

  <https://vercel.com/blog/introducing-geist-serif>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8ed7ef5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz6wzt8FVM0IFffNyVXWJzYDEWH3X5MpiaAvHvjULjBlTrM4ibqqYug29lO8hjdVjV3MPjnAesib74nDx0WZic9NqqvBTPh3iaBfXwA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Preact v11.2** —— 通过 `preact/compat` 提供了 React Compiler 输出的运行时，另外支持 shadow root 中作用域化的自定义元素注册表。
* **XState v6.0 Beta** —— 公开 API「不再有计划中的破坏性变更」，同时 `@xstate/react` v7 也已进入 beta。
* **TanStack Redact v0.3** —— 这个轻量级、仅同步的 React / React DOM 替代品新增了面向 Webpack 与 Rspack 的浏览器 SPA 插件。
* **React Native v0.89 RC** —— 文本布局与原生模块调用更快，旧的 bridge API 已被移除。稳定版预计在 12 月发布。
* **Storybook v11.0 Beta**

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ef12586f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550502%26idx%3D1%26sn%3Daf224a6610d8d29eca02cc5a8bb15c32)

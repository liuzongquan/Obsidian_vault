---
title: "JavaScript 中文周刊 #263 - Nudeps：无需打包器的 npm 导入"
source: "印记中文"
category: "综合"
score: 62
published: "2026-11-27T16:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550696&idx=1&sn=57585924bf27b0d4f19ddedab96fd0e8"
tags: ["Nudeps", "jQuery 4.1", "import map"]
---

# JavaScript 中文周刊 #263 - Nudeps：无需打包器的 npm 导入

JavaScript周刊第263期汇总Nudeps免打包npm导入、jQuery 4.1发布、Solid 2.0稳定等前端动态。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550696&idx=1&sn=57585924bf27b0d4f19ddedab96fd0e8)

## 内容

原创 印记中文团队 2026-11-27 16:30 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89e3abe7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfz21BXzLJsU0flMHvFib4ScwXjBja1V0Yox0rEjSOT3BicyxpCic3cOOSAY9u26zISKxndvichur8qia2Qh5aq5lT5Ho39lIOHoecT8%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8651985&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfxCQP6k8JYvl8zlsRVDY8cOUK3IsqLGDNXZSlEdcc1u9AqU6fvUvDxEqUO4z8olDiaKgqHLDn52N6XMwQaxl5f8lJcMSX7x8iaibA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Nudeps:用 import map 实现「装了就能按名字导入」的免打包 npm 依赖；jQuery v4.1 发布、v3.8 迎来最后一个功能版本；Solid v2.0 正式稳定，其元框架 SolidStart 同时退役；Chrome DevTools 支持用原始变量名调试压缩代码，TC39 议程推进文本导入与不可变 ArrayBuffer，Ladybird 进入 alpha。

> 编辑：TimLi

🔥 本周热点

**Nudeps：像打包器一样导入，却不背任何包袱** — 想象一下：`npm install` 一个包之后，不必再借助打包器，就能直接在浏览器里按名字导入它。Lea 与 Dmitry Sharabin 的新工具用 import map 做到了这一点，而且还会自动帮你把 import map 保持同步。运行 `npx nudeps install`，再把 import map 的脚本加进你的 HTML 即可。这里还有演示可以一试。Lea Verou

**长按识别二维码查看原文**

<https://lea.verou.me/blog/2026/nudeps/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ab77b7b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzibHyMCjWgib2dWiaaR08Mfqic334PxPF04oHSltbibjcrClL5S3G0BaMUDY8UkD1PfYJusSjvpkGsmorWT5wiaUibVEtocPicicyXAcics%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 这项工作延续了 Lea 今年早些时候那篇颇受欢迎的文章：Web 依赖已坏，我们能修好吗？

**长按识别二维码查看原文**

<https://lea.verou.me/blog/2026/web-deps/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8565bc63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfws9bciag3Fo39ZZWE8qzibFCGKRe3wPFHIvgmf98c0vSyyTJnMJI8ldRFaZFdhtDDMpVRozhNBLWGmUXIQIeP7bt6Qzdl5ju7hY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**jQuery v4.1 发布（同时向 3.x 道别）** — 我们大多数人可能已经用不上它了（State of JS 2025 的受访者中只有 16% 还在经常使用 jQuery），但它依然活在约 63% 的站点上。所以如果你的站点也算其中之一，这两个版本都修复了一个选择器缺陷（它可能让页面卡死），而 v3.8 是 3.x 计划中的最后一个功能版本。Timmy Willison (jQuery)

**长按识别二维码查看原文**

<https://blog.jquery.com/2026/11/17/jquery-4-1-0-and-3-8-0-released-passing-the-torch/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c7b7d0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxziaLiasgvH4cWXJ3XTUibhqXT110rhaJpch32eCrmtZ8LwyyvMQ0zrKZaqgHNIKXibibCAJxhbZtu3NLSpnoIZ4k6SWlfIq1pmvibk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6588974d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfwt9hG7l39tPXWVt8TWrpJL6NoOtrqaU0bF9Ihg1zkppTkQp2LZODC4MgrQj99duZ5p0nD7gVk2Qk4p6h4WK9EULb8cbCIweick%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**快讯：**

* Chrome 157/158 的 DevTools 现在可以用原始的变量名与函数名来调试了（见上图），只要 source map 中带上了 scopes 提案的数据，压缩过的代码也一样。

  **长按识别二维码查看原文**

  <https://developer.chrome.com/blog/new-in-devtools-december-2026>#sources\_original\_scopes\_view\_stack\_traces\_and\_expression\_evaluation\_with\_ecma-426\_source\_map\_scopes

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98745baa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfx45XQLPKx6SvIjDSk5bibBm66PQiaxJMibic9oIib5Wd8YHkw06ia6gmCIO2F0qe42y3Vf0VKR8eia3GC6mm0K3wNTUUEysIsYHQjEgY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* TC39 下周又要开会了（这次是远程进行）。议程上，文本导入进入 stage 4、不可变 ArrayBuffer进入 stage 3，基于 AbortController 的取消机制进入 stage 2。

  **长按识别二维码查看原文**

  <https://github.com/tc39/agendas/blob/main/2026/11.md>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b914efc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxU74icUBbNolCicXazuo9Y8V9fjLBg0FNVRE1FibTe5fL3fuUlqpa8rkd4NzQuopalaGmDNfs693oabTEafnhuh3EzlNnUGdD7UA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Ladybird 这个「真正独立」、完全从零构建（连 JS 引擎也是）的浏览器已进入 alpha 阶段。Simon Willison 在这里试玩了一番。

  **长按识别二维码查看原文**

  <https://ladybird.org/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f914d1a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz2OcuZAUYvOfjWmIMe6RKUX0rvSNiap09VWTU210JO95OEyrr0ickmuR5KOPE8APsHAicLTviaxQKs0ficia2Bicbclol3K0icticdBicgA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

**究竟是什么在运行你的 JavaScript？引擎与运行时之别** — 界定一门语言的边界、以及支撑它的运行时的边界，往往并不容易，JavaScript 尤其如此：它的历史与起源都相当另类，诞生于浏览器之中。Mara 梳理了其中的关键部件、宿主运行时与 JavaScript 本身的区别，以及各种 JS 实现在不同地方各自划下的那条线。Mara Averick

**长按识别二维码查看原文**

<https://blog.stdlib.io/what-runs-your-javascript/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3db789c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzNVWG3PTSkaE4Dr9Pxu4OYHvw9NrYGxkwmG4icusKqcPrmzERQjXohqlianTuHkaU8of7d5M72oNQTYBGQTl5ywHWEYrQ1kdiaP4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 JavaScript 引擎动物园本身就值得一逛：这是一张收录了 139 个 JavaScript 引擎的数据表，涵盖合规性、所用编程语言等等。

**长按识别二维码查看原文**

<https://zoo.js.org/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=34a8945c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzs7EFia9icOaTUKMm8CFhr6tvRzkXDdm0NALLVpp64T1sz45yMxD0ucl1FfWAwiaR1L5y8KbVK3sicibvgm4VcHx8DLgibqZb4d3nic0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**我为什么转向 Vite+** — 统一的 Vite+ 工具链值得采用吗？Vue 核心团队的 Ben 分享了它在自己那个 9.7 万行项目上的使用感受，结论是值得为此付出相应的成本。Ben Hong

**长按识别二维码查看原文**

<https://www.bencodezen.io/blog/why-i-switched-to-vite-plus>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cc0bf1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyrP03UicTAuAd4rbujwZPuOuvCx4kAUQg5icGCnJmsfE9IB5Ze3OBAib4ichyIXRbeLS8lR5W6d3lLlgSomMWtovmKfNVHcb0icjzE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**自定义渲染器：Svelte 现在可以走出 DOM 之外** — Svelte 组件现在可以渲染到 WebGL、原生 UI 甚至终端——只需用一个「自定义渲染器」告诉 Svelte 该如何在那些环境里创建与更新节点。该特性在刚刚发布的 Svelte v5.59 中仍属实验性。Paolo Ricciuti and the Svelte Team

**长按识别二维码查看原文**

<https://svelte.dev/docs/svelte/custom-renderers>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15d4e6bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfytIEiaZ2icYeMDoeafpf8PtOChMCPaibdXFtHrjj2AQHwg2ib0Q1qEyOOduHzzXnG85YeBUUibViaktPnXPibib1QibmwicfiaH9GGx57SmM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 一个体现其潜力的例子：gpuix-svelte 借助 Zed 编辑器的 GPUI，把 Svelte 渲染成了原生桌面应用——又一个 JavaScript 桌面 / GUI 应用方案！

**长按识别二维码查看原文**

<https://gpuix-svelte.stanislav.garden/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=558dc7aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfw0eiczLrlRPoLhIQ0oreVmicvMwiahYSSu9MK2N0gOvKibvFwg9gwcbjFpUJfWzdcJ3qc3Yu9Tc0jr5fbSzMNogF9XEwCMMUQZibx4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**绕过 iOS Safari 对 Canvas 的 60 FPS 限制** — 众所周知，Safari 默认把页面刷新率限制在 60 FPS，即便在刷新率更高的 iPhone 上也是如此。但 Rida 找到了一种取巧的办法，能让 canvas 渲染与触摸输入提升到 120…Rida F'kih

**长按识别二维码查看原文**

<https://rida.dev/blog/bypassing-ios-safari-60-fps-limit>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6c3a62f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz7bPO1rLCB0Fm6udnXQSaVthaBicibSmqzDxu2JqH4Wf4GyYlEDN8PINnUnlM5zZQbo4yZXHxicMVo8HKeRkRRV7ibeNruWOhVLGA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **为了移除 Moment.js，我们先让一切都依赖上它** —— 在不改变各语言环境下用户可见行为的前提下，替换掉了约 1000 处日期处理调用点。Medhat Dawoud

**长按识别二维码查看原文**

<https://medhat.dev/blog/removing-moment-js/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fb429c27&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzR8RRXsl6W2Qv383R6BH1fdUG6VC6iaYAiaicgfI8ezLcVLZQAp0eiaFOuFrprDSnHznU7sLC9tpPLu48SM43QU9a8DsvBkzm83Qc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **Chrome 的预渲染很奇怪** —— 它甚至能在你还没在地址栏按下回车之前，就运行起你站点的 JavaScript。Tom Bennet

**长按识别二维码查看原文**

<https://tombennet.dev/blog/chrome-prerendering-is-weird>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e80fa7ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyFBdNBzNDljQxuaKDyyjicSfXqnY4C0yfglp4C4RXmE7qFCn8KAfmXDicToxsKeGCyAPic1DUPZxnjn63q4sPYQl5TgE0a6vibz2M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **Angular v22.3 有哪些新变化？**Cédric Exbrayat

**长按识别二维码查看原文**

<https://blog.ninja-squad.com/2026/11/18/what-is-new-angular-22.3>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a94b75ad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxW0OeTAe5mdXMxKWDgK9w4qE9u7micqd9vqZ3iaibtcxAicjjLtzpJTSUT9z3vrTibeTVtASDp4nFjWLKtWHPvLP3iaA7h8eabbib3Zc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4fc38fb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfzcjIVeM1XhFZ8MYwYK5GicbURFxx2EUdApKiaJMictm2uMoiaGmrzr0gyXx0rrxNF7cvAqHOwPaYYNggSBwCXvFm9rrb6tKXL3HsA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Component Party：看看 Solid v2 有哪些变化** — 这份久负盛名的 UI 框架「罗塞塔石碑」（它本身就值得重温）如今也覆盖了 Solid v2，你可以对比看到大量代码示例在 v2 与 v1 之间的「前后差异」。Mathieu Schimmerling

**长按识别二维码查看原文**

<https://component-party.dev/compare/solid1-vs-solid2/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=528d26cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzbC6iaWjiamQPbN0PuFSExB4KjyoO2VtDGBAGLazibBqwRS4sKuTniagBgricMegwQEQeTgDy4zwwq5NPYIpLVm148drk5A5HqTUFs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Solid v2.0：漫长的等待** — 距离 v1.0 五年之后，这个基于信号的 UI 框架终于稳定下来，并把异步直接内置进了它的响应式图中（只需在计算中返回一个 promise，下游的一切都会自行处理）。Ryan 解释了他的思考，以及 SolidStart 这个元框架为何就此退役。Ryan Carniato

**长按识别二维码查看原文**

<https://www.solidjs.com/blog/solid-2-0-the-long-hold>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16c54506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfx5CwV5RLCoMSK6SMBxXYBQ4iaBhKhLic3y3fyXXqRACNibvOC0cWFAH2njicW9KztickypBgbDtIHpa29FCllX6vhaybgdUgCdvEcc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 Ryan 在一场 20 分钟的 ViteConf 演讲「元框架已死，元框架万岁」（The Metaframework is Dead. Long Live the Metaframework）中进一步阐述了后一点。

**长按识别二维码查看原文**

<https://www.youtube.com/watch?v=DAmvChHdqbk>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db35c466&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzNVH9W6IroDMSG1ODmJ4WhbGKnzaPnLzicsKnmTyb09RyWWZWDqfWwFy4qFBia5WGplKa0Iia5XOVWTibxPhoXQMseYCibyQ5U9kS4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**vlt 向所有人开放了它的 npm 包镜像** — 全新安装往往会花掉大量时间下载包元数据，而 vlt 的 registry 返回的内容少得多，安装时间可以缩短 20%–70%。如今不再需要账号或 token，不妨试试它是否适合你的项目。Erick Wendel (vlt)

**长按识别二维码查看原文**

<https://vlt.io/blog/free-public-npm-mirror>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=445e2b0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfw1hbM1y4nRibPsYWD33wNHzAicsPN5Js8A2tpBjsM3KyKALkZZZ09BN4BIhUeB6CTdbuYheicJvyEVBVftx6icsZuw5ibHhcmg0Ric8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Astrobook：一个极简的 Storybook 替代品** — 这款备受欢迎的 UI 组件 playground 的替代方案，支持 React、Vue、Preact、Svelte、Solid、Lit 与 Astro。演示站点中提供了多个框架的示例。Ocavue

**长按识别二维码查看原文**

<https://github.com/ocavue/astrobook>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1003a00e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzEib72d8grKC9wl9FB4eIAXIhicnoxx3ScLESyRRaL7yMwwPzvicmBREM19bNGoIZkAmGFLjicQoxqlaxDkVicIZRBJIwemwuibMnxU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8263ad1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfz6Z4E8WfVp9CgPJGazVsmzrEm7zjhNvFpA6qm8umQcRSBOEPOrHWl7EPDTF5lyT0nWe7Hibaf1liaLriaTUddCfxQ64UwXzWZwww%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

* React Anatomy（上图） 是一款 DevTools 扩展，它会把正在运行的 React 页面拆解成 3D 图层，展示其中的组件以及实时的 props。安装之前你可以先试用一下演示。

  **长按识别二维码查看原文**

  <https://react-anatomy.com/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bc53e714&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzWrUqjUAPias5ZYbgeo0icjgOR8aaUpVODibmgP5qgdAKjbZEJJl7aFBx6XpIJRWkicNZdAXShnS9mutQlSkD2UyjAAbYBYib1EBPI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🔒 被劫持的 GitHub 账号正被用来攻击那些未打补丁、存在各类 React 与 Next.js 漏洞的服务器，并公开泄露窃取的凭据。这里是一些需要检查的事项。

  **长按识别二维码查看原文**

  <https://opensourcemalware.com/blog/react2steal-github-actions>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=be0cb9ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwGvCdCZASywGgKOrvdSMw7PtkribLVVCWbafHkmnF96STRI74ibGcrNf9IgpWuw0zuQZdHUSjSymNNdc9SJvvicXGXRIC21vZWZo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🗳️ State of JavaScript 2026 调查即将截止，如果可以的话不妨参与一下。浏览器方向的开发者很看重这份结果，所以很值得做（而且他们设计问卷的方式意味着你还能顺便了解到各种 JavaScript 特性）。

  **长按识别二维码查看原文**

  <https://survey.devographics.com/en-US/survey/state-of-js/2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b1853cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwT7aFbgg6bp3sjKhcVDbrsts4rsnDC1VztFKAFhPmkvIWjFHqpohQKibqDzm5Lku9uWzhRGGdyja7O4HGkdbIxQzDDRwQUKhao%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 📊 说到调查，Devographics 刚刚还发布了 State of HTML 2026 的结果。Kilian Valkhof 在这里做了总结。

  **长按识别二维码查看原文**

  <https://2026.stateofhtml.com/en-US/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dba28ae8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwEAbDwkmrpD1XJrRxYiaxKiaia4ibnghTlPO60MTNZGBYWaDeKEQQ3bZb0QYnXmavicnSibIU2WlnMDHmU97kaiaEh0g6biamDJvSVNw8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **webpack v5.113** —— 在新增的内建 HTML 与 CSS 支持之上，webpack 现在会为 `<style module>` 块中的类名加上作用域，并同步更新 HTML 中匹配的名称。
* **Bun v1.4.5** —— 一个安全版本，修复了 HTTP/3、TLS、DNS 与 Zstandard 方面的问题，影响 `Bun.serve`、`fetch` 以及若干 `node:` 模块。
* **Jimp v2.0** —— 纯 JavaScript 的图像处理库迎来了一个大版本，并且开始支持动态 GIF。
* **Nuxt v4.7**、**DOMPurify v3.5**、**Redux Toolkit v2.15**、**NestJS v12.6** 与 **vlt v1.8.1** —— 本周一同发布的一批版本更新。
* **melonJS v20.17** —— 这款热门的 2D 游戏引擎现在改由 GPU 来绘制等距与六边形的 Tiled 地图。
* **Replay Node v26** —— 一个「时间旅行」版的 Node.js（仅支持 Linux x86-64），它会录制一次运行过程，以便事后调试。
* **Frappe Charts v2.3** —— 简单、零依赖的 SVG 图表库，新增了坐标轴标题。
* **OpenSheetMusicDisplay v3.0** —— 一款渲染 MusicXML 乐谱的工具。
* **jest-dom v8.0** —— 为 Jest 与 Vitest 提供的自定义 DOM 匹配器（仅支持 5 及以上版本）。
* **Svelte Flow v2** —— 基于节点的 UI 库。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=07ee536a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550696%26idx%3D1%26sn%3D57585924bf27b0d4f19ddedab96fd0e8)

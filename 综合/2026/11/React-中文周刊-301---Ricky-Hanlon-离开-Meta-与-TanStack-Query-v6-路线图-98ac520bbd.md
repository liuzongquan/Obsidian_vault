---
title: "React 中文周刊 #301 - Ricky Hanlon 离开 Meta 与 TanStack Query v6 路线图"
source: "印记中文"
category: "综合"
score: 66
published: "2026-11-29T10:36:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550743&idx=1&sn=5a9d6dcc9eaeef579ef9fb60c9defe5e"
tags: ["React周刊", "TanStack Query v6", "React基金会"]
---

# React 中文周刊 #301 - Ricky Hanlon 离开 Meta 与 TanStack Query v6 路线图

React 中文周刊第301期汇总：Ricky Hanlon 离开 Meta 但继续参与 React，TanStack Query v6 计划仅保留 ESM 并以 React 19 为基线。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550743&idx=1&sn=5a9d6dcc9eaeef579ef9fb60c9defe5e)

## 内容

原创 印记中文团队 2026-11-29 10:36 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1330ac96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfyBe7KdIKnEtFibYxFy7icOCiaZLQunL4BrNWuHE8tKXpaVoe2wX7YrM5r92UlMjPJ517xk77705iaSABjOOVBOXX8OUBRJKvUssa4%2F0%3Fwx_fmt%3Djpeg)

本期看点：Ricky Hanlon 离开 Meta（但没有离开 React），他指出「React 核心团队的大多数成员都已离开 Meta」， React 基金会是新方向；TanStack Query v6 公布路线图：清理、仅保留 ESM、以 React 19 作为基线；Generative Loaders：生成式 UI 的加载状态。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f727a5d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfx0BLyic5crmwLDbicPzu4P0YhtMOZXjFibBDzSIZ9TJSmlYhfL5oKCRwOKH8amVF8FuhRKwyxrFjK1F4LAibbcSgibEfZ8n946OHgw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Ricky Hanlon 离开 Meta（但没有离开 React），他指出「React 核心团队的大多数成员都已离开 Meta」，而 React 基金会的成立已让我们看到了方向；TanStack Query v6 公布路线图——清理、仅保留 ESM、以 React 19 作为基线；Generative Loaders：生成式 UI 的加载状态。

> 编辑：TimLi

🔥 本周热点

**Ricky Hanlon 离开 Meta（但没有离开 React）** — 在帮助 React 从「每周 400 万次下载」一路走到「2.5 亿次」之后，Ricky 离开了 React 的诞生地，并指出「React 核心团队的大多数成员都已离开 Meta」。与其说是大新闻，不如说是一个时代的结束——他仍会继续做 React，而今年 React 拥有了自己的基金会已经让我们看到了方向。Ricky Hanlon

**长按识别二维码查看原文**

<https://bsky.app/profile/ricky.fm/post/3n35lo3frik2z>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82e2a59d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwwMKUjjgTnQzYHZh4rfwVz8FsTEXKQicbkiafjoZW5SOb1lI4LrwmQnVMiaUgqMnRDmAfvFAZOnynJYJmmj8rAwq94fhZNrnXiao0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 2013 年推送 React 第一份公开代码、并参与促成基金会成立的 Paul O'Shannessy，也在今年离开了 Meta，他写了一篇回顾在那里的 14 年。

**长按识别二维码查看原文**

<https://zpao.com/posts/14-years-at-meta/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bea857ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzhFHxVPRkNaBEdapogVp5jVupyhCw3CUeDCNVvaYGMEkdp5OATz6P0U52KuDx8HVsvmPa8QnVkq1gWSDFfqny4356NZ5jh4GA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**TanStack Query v6 的路线图** — Dominik 分享了 TanStack Query 下一个主版本的计划，重点在于清理、仅保留 ESM、以 React 19 作为基线等等。用他的话说，「我们会破坏一些东西，但不会太多。」如果你有想法，欢迎参与讨论。Dominik Dorfmeister

**长按识别二维码查看原文**

<https://github.com/TanStack/query/discussions/12669>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28a48066&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy9lvicQ0xeiawIuljv99N4efFyhg2CbfpC207fOrxlOYzaFh1Cd9tEobyX9yGxAVvvOXNYotcZ3QmgDEQwfPxKdiaNqbIkbhB1KU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**你的工具正在把 npm audit 的结果藏起来** — 在一个全新的 `create-next-app` 应用上运行 `npm audit` 会显示「0 个漏洞」，但 Next 内部 vendor 了 100 多个包，而审计根本没注意到它们。为应对这一点，Zach 做了 📊 原型污染报告，对比多个框架的行为以及被 vendor 依赖中的漏洞。Zach Leatherman

**长按识别二维码查看原文**

<https://www.zachleat.com/web/npm-audit-report/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a16435c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzKnHYzveiaNC28MYshIk1DAlzJnYlGB1HOqSiaY79aFcrBweEA0yicWfukrqmwZqOHvFozZkOzcslgJDPbwWmTia3Deaalebd6phU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**超越 onSubmit 的 React 表单** — 看看用三种方式构建表单的差异（使用 `onSubmit`、React 19 的 `action` prop，以及 `onSubmit` 加上 `useTransition`）。三者各有优缺点，文中给出了一张对比表。Giorgi Moniava

**长按识别二维码查看原文**

<https://www.gmoniava.com/blog/react-forms-beyond-onsubmit>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97d5abb1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwv1rMibCuJpon38aWgRZibqmKMjZtYtDibOiaA2dG8aGCPbOPl4KXKZ2ia1lVbaticcL0KvWMbicbaoM2pfPCN4q4e4yiaiagjjKicKew6Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **你能确信地从手机上发布到生产环境吗？** —— 一位 Expo 工程师如何在散步途中修复了一个 bug，并发布了一次热更新。Rami Maalouf (Expo)

**长按识别二维码查看原文**

<https://expo.dev/blog/ship-to-production-from-your-phone>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=42d27085&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyiaYnUFogqfiaWgbVjt3BD6ibId39Du8179DWhmia2KcP19XRtQ7C7iacTCc7KkIqbQqYCt6vlQ8X5AnhQGY8icxDia2fD1hhg1gbTOw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **Base44 为何改用 TanStack Start 生成新应用** —— 不再有 SPA 加独立后端函数，改为全栈应用。Netanel Gilad (Base44)

**长按识别二维码查看原文**

<https://base44.com/blog/base44-apps-full-stack>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4ffa6e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy5vcOic18yia1kxIBYkFjsibibYib2DICL70JofzRcqADIrCapCcG3DBU1FibfeDL4ZenhdKCk6OwiaRSMj9icMuA5YbedzEibKJ5R0wUk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **构建坚不可摧的 React 组件** —— SWR 联合创作者重跑的一篇经典文章。Shu Ding

**长按识别二维码查看原文**

<https://shud.in/thoughts/build-bulletproof-react-components>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4eec96c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwWOlegl8wzo2as6VChm0q37G3iczzJzYChB3yibxGpJtBZnThxOXDVZRgiaWfQBF9PdNvxK2ubM0BcOBVWmfZlShwHDQ37DgCuxc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **当 React Testing Library 属于 DOM 的一部分时，它会更快** —— 一个有意思的思路。Scott Cooper

**长按识别二维码查看原文**

<https://sigh.dev/posts/vibecoding-faster-react-tests/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=374fcf83&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfx6ttAPuNuw3ibOQJQBvLMekEUadP3BVcbicpFu8JjNCWGUhCLGy6ticYXoUxF9Hc7fqbRicLs90uXRUoxAACKX3BSfQ4cnYiaJX6GM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32afd14b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfwNQgibq0gRYGmibjibqV1JlcOf5adGjWRV1Av5NqYLZbnhqh8nJufH2kqf4HbW4hFVb7rLFo6m1jGcjOKnZAiah5kOLpXR8fMiaGSg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Generative Loaders：生成式 UI 的加载状态** —— 近五十种优雅且无障碍的加载态，用来展示 UI 中的「思考」时刻，比如 LLM 正在生成文本、图片正在生成，或者仅仅是某个后台进程正在处理某件事。Kasturi Khanke

**长按识别二维码查看原文**

<https://generativeloaders.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7bb1a5f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfz9yiaHCicdMnzNbnwcSrCoJ0iaMSGrQuLp4FCliaE80SWZ1e2N4JaXeLm8XrEq8oTJicI6o3h7kL48b6g2Rno6aaLPbNWgchmn9CPg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🔊 **按钮音效：为你的 UI 配上触感点击声** —— 备受欢迎的开发者博主 Josh（我刚了解到他还有音频方面的背景）为我们录制了各种点击与开关音效。仓库里有一个 useButtonSounds hook，而且这个网站可以让你快速试听全部音效。Josh W. Comeau

**长按识别二维码查看原文**

<https://buttons.joshwcomeau.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=207f34d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwZjHM7EHGwpK4wd4XeMv2L96jhXJuALxBjibIfyPTecxvT2jFsQCoJc2WqibrhpWy8KoQoAtgey2WYQgew7sEQxwdaga0HyoRDM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Sashay：可滑动、可调整大小的 React 面板** —— 让用户通过拖拽、以及面板边缘之间的吸附来按自己想要的方式排布你的应用（在手机上，边缘会变成标签页）。首页本身就是一个很好的演示。Carl Vitullo

**长按识别二维码查看原文**

<https://vcarl.com/sashay/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ca05c36&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwCbx3pDxAGvZIEoo2k4pZ640q5NoyV8UrC6YvezvJVgGrmDHGK5vUawtr5zTfy5gR8yy166p7HROqhf6D0usMibcIfRE68s3DE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Exact：Expo 的实验性全平台应用框架** —— 它不是 React，但看到这家支撑了大量 React Native 工具的公司打造一个由 Rust 驱动的多平台应用框架还是很有意思。一个重点是做到「agent native」。Expo

**长按识别二维码查看原文**

<https://github.com/expo/exact>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a8dd256&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxBWINJnxxicBbVe4uHoRKYEj7HRwgGLZTIlBOh9vibZIFy4zzTZia0FDH5ianHNew9b64vQUtJOTAFeSK9UibmhTT77lzdzcpXJ0Y8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**File Viewer：面向内部应用的浏览器原生文件查看器** —— 为 Office、PDF/OFD、CAD 文件、压缩包、邮件等棘手格式提供只读视图，并提供 React、Vue 与 Svelte 的集成。文档站点上既有可试用的 demo，也有所有受支持格式的说明。Flyfish Dev

**长按识别二维码查看原文**

<https://github.com/flyfish-dev/file-viewer>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15c789af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwiawkliagzjq1ueNSp9QyIcxmrnBaCsBkmLh6ZWjOgW7HgXRCU67LTFC7GMUssbGKg9ibYmrcyw0ickwjicxSxfoUeCmLUBwpcOCfs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

* 🤖 Vercel 的 eve（一个用于构建 AI 智能体的 Next.js 风格框架）已达 v1.0。它**不是** React 项目，但包含针对 Next.js 与 TanStack Start 的集成，还提供 React 绑定来构建你自己的智能体 UI。

  **长按识别二维码查看原文**

  <https://eve.dev>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2486dc50&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwj85e5msB9ygu243WUgDUoTOGlNKicqXXAVYlc9sd34IWbbQaZESngRicxwDfKOoxSdHjydlG7ic83JtHBicJ3hLYJ2PSL5Vg5CkI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 如果你正在生产环境的打包产物里追查 bug，Chrome 的 DevTools 现在能在作用域、调用栈与控制台中显示原始的变量名与函数名（前提是 source map 遵循「scopes」提案）。

  **长按识别二维码查看原文**

  <https://developer.chrome.com/blog/new-in-devtools-december-2026>#sources\_original\_scopes\_view\_stack\_traces\_and\_expression\_evaluation\_with\_ecma-426\_source\_map\_scopes

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=068db966&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwlF1Vmd9m95TndTHLacL3hudvzGdYfSM0HiaKZibVic2vWDw1QKpjIAs9cvNxKGiaBbSCdUGJNDBF9HN7JiadIK3fYWPzCgia0iaSGYU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🗳️ 《State of JavaScript 2026》调查即将结束，如果你还没填过，值得参与一下——这也是把较新的技术纳入视野的好方式。

  **长按识别二维码查看原文**

  <https://survey.devographics.com/en-US/survey/state-of-js/2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d450768c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxEE4AnLoeiblYU3icpIZDSf5Lic9ukPhLXWursOzBtwfKH6Po6I4n0feuo44BprERAryBCUaLS67pXw6apGq8uYLBBZGMTQE0ufc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🎉 Svelte 团队正在庆祝这个项目的十周岁生日。

  **长按识别二维码查看原文**

  <https://svelte.dev/blog/ten-years-of-svelte>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=da4e6fe7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfx2qkGWKomSeYdOH4q7Y8ZoDU9yeff2JtBYZNzs9UqJ8TEibGBCa6aEzNkdNmP6lv06IuCOn0FTAznJpy8jd3EMtyrSCWUwWEA4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **react-pdf v11.1** —— 在你的 React 应用中显示 PDF。现在基于更新版本的 PDF.js，性能与文本选中体验都有改善。（含在线演示的主页）
* **jest-dom v8.0** —— 为 Jest 与 Vitest 提供的自定义 DOM 匹配器。注意 Vitest 用户现在需要 Vitest v5 或更高版本。
* **Voltra v2.7** —— 一种以 React Native 组件来构建 iOS 实时活动（Live Activities）与小组件的方式。
* 📊 **echarts-for-react v3.1** —— Apache ECharts 的 React 封装。
* **Material UI v9.6** —— 一套功能完备的 React 组件库。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=05704e38&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550743%26idx%3D1%26sn%3D5a9d6dcc9eaeef579ef9fb60c9defe5e)
